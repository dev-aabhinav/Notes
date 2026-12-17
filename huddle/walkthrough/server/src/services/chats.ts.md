# `server/src/services/chats.ts`: chats, messages and receipts

## What this file is for
All chat logic, used by both the REST routes and the socket handlers: open a direct chat, create
a group, list chats, load history and catch-up, **send** (the heart of ADR 0021), move receipts,
leave a group, and delete chats during account cleanup.

## Concepts first used here

### Persist, then acknowledge, then broadcast
```mermaid
flowchart TD
    A[send: clientMessageId already stored?] -- yes --> R1[return stored message, duplicate: true]
    A -- no --> B{text or image?}
    B -- neither --> E1[400 EMPTY_MESSAGE]
    B --> C{direct chat: still friends?}
    C -- no --> E2[403 NOT_FRIENDS]
    C --> D[upload image, if any]
    D --> F["$inc lastSeq where _id and members.user = me"]
    F -- no match --> E3[404 CHAT_NOT_FOUND, delete uploaded image]
    F --> G[insert message with seq]
    G -- duplicate key --> R2[a racing retry won: return its message, delete our image]
    G --> H[update lastMessage preview if newer; my receipts = seq]
    H --> I[broadcast message:new to chat room]
    I --> J[return message: the caller acks the sender]
```
Nothing is sent to anyone until the message is in MongoDB. If the server crashed after the
insert but before the broadcast, recipients still get it through catch-up; the opposite order
(broadcast first) could show a message that was never stored.

Hostel analogy: the office first files your letter in the register (persist), gives you a receipt
stamped with its register number (ack with `seq`), and only then rings the recipients' intercom
(broadcast).

### Check membership in the same atomic step that takes the number
`findOneAndUpdate({ _id: chatId, 'members.user': userId }, { $inc: { lastSeq: 1 } })`. If the
user left the group a millisecond ago, the filter matches nothing and no number is taken. A
separate "check, then increment" would have a gap where they could still send (a "time-of-check
to time-of-use" race).

### Gaps in `seq` are allowed
The number is taken before the insert. If the insert fails, that number stays unused. Closing
gaps would need a transaction around both writes for every message. Nothing needs gap-free
numbers: catch-up asks for "everything after N", and order only needs increasing numbers.

### Duplicate check before and after
- **Before** (`Message.findOne({ sender, clientMessageId })`): the usual retry finds the stored
  message and returns it, without taking a number or uploading the image again.
- **After** (duplicate-key error on insert): two copies arriving at the same moment both pass
  the first check; the unique index lets only one in, and the other returns the winner.
- Same id in a different chat → `CLIENT_ID_REUSED` (never return a message from another chat).

### Clean up uploads on failure
The image is uploaded before the number is taken (a failed upload wastes nothing). If anything
after it fails, the `catch` deletes the image from Cloudinary, so no orphan files pile up.

### `$max` for receipts that never go backwards
`$max: { 'members.$.lastReadSeq': seq }` sets the field to `seq` only if it is larger. The
positional `$` means "the array element matched by the filter". Combined with `$elemMatch` in the
filter (`members` element with `user: me` and `lastReadSeq < seq`), an update that would change
nothing matches no document, so the function knows nothing changed and broadcasts nothing.
`lastSeq: { $gte: seq }` stops a client from claiming to have read messages that don't exist yet.

### Announce: room join + event
A new chat calls `hub.joinChat` (members' open sockets join the room) and then sends `chat:new`
to their user rooms, so the chat appears and works without anyone reconnecting.

### Same 404 for "missing" and "not a member"
`loadChat` filters by `_id` **and** `members.user`. A stranger guessing a chat id learns nothing
(not even that it exists).

## Block by block
- **Types `ChatView`, `MessageView`**: the public shapes. `ChatView` is identical for every member
  (no "my unread count"), so one object can be pushed to the whole room; clients compute
  `lastSeq − my lastReadSeq`.
- **`toViews`**: one query loads all members' names/avatars for many chats (no N+1); members
  whose accounts were deleted are left out.
- **`toMessageView`, `messageView`**: message → public shape; `sender: null` if deleted; image
  URLs built from the Cloudinary id.
- **`openDirect`**: find the visible user; refuse self; return the existing chat if any (even if
  no longer friends, so history stays readable); otherwise require friendship and create. A
  duplicate key means someone else created it at the same moment: read theirs. Returns
  `created` so REST answers 201 vs 200.
- **`createGroup`**: dedupe ids, drop myself, require all to be friends, create, announce.
- **`list`**: cursor on `(lastMessageAt, _id)` like the feed (ADR 0022), limit+1 to know if
  there is more.
- **`get`**, **`messages`**: history (`before`, newest first) or catch-up (`after`, oldest first,
  capped at 100). Cursors are plain seq numbers because seq is already a unique, ordered position
  inside one chat.
- **`send`**: the flow above.
- **`markReceipt`**: described above; returns `{ changed }`; the 404 check runs only when nothing
  changed (to tell "not a member" from "already there").
- **`leave`**: groups only; `$pull` me; my sockets leave the room and get `chat:removed`; the
  last person out deletes the chat; otherwise the others get `chat:member_left`.
- **`chatIdsOf`**: ids for a new socket to join.
- **`deleteChats`** (exported, used by account cleanup and `leave`): messages, chats, then images.

## What would break if removed
- Persist-before-broadcast: a failed write after broadcasting shows "ghost" messages.
- Membership in the `$inc` filter: a user who just left could still post into the group.
- The pre-check: every retry would burn a seq and re-upload its image.
- The duplicate-key fallback: two racing retries → one gets a 500 instead of its message.
- `lastSeq: { $gte: seq }` in receipts: a client could mark "read up to 1,000,000", hiding unread
  counts for future messages.
- The `$elemMatch` "less than" filter: every repeated read event would broadcast a receipt.
- The image cleanup in `catch`: failed sends leave orphan images in Cloudinary.

## Updated in M7: `send()` from 9 database round trips to 6

The load test showed both API processes at about 100% CPU and MongoDB at about 130%, with failures
from 600 msg/s up. `send()` made 9 round trips per message:
1. duplicate check;
2. hydrated chat;
3. friend check;
4. `$inc` seq;
5. insert;
6. preview update;
7. read-marker update;
8. reading the new message back;
9. populate the sender.

Now there are 6:
- **Lean chat read** with only `type` and `members.user`. "Lean" returns a plain object instead of
  a Mongoose document, which skips the hydration cost.
- **Friend check plus sender summary in one query:**
  `User.findOne({ _id: me, friends: them }).select(SUMMARY_FIELDS)`. Null means not friends;
  otherwise it is exactly the name and avatar the message view needs.
- **No read-back.** The view is built from the saved document plus that sender.
- **One update pipeline for the preview and my read marker.** An update pipeline (an array of
  stages with `updatePipeline: true` in Mongoose 9) computes new values from the stored document
  inside MongoDB, atomically:
  - `lastMessage: $cond(stored seq < this seq, new preview, keep)`;
  - `members: $map` over the members, `$max`-ing my two counters (never backwards).
- **`$literal` around the preview.** In a pipeline, a string starting with `$` means a field path.
  A user typing `$lastSeq` would have their text replaced by a number. `$literal` says "this is
  data". It is covered by a test, and removing it fails the test.

**Result.** Measured by running the old and new images alternately on the same stack:
- the sustainable rate went from 500 to 1,000 messages/s;
- at 800 and 1,000 msg/s the old code had 85–94% errors, the new code 0%.
