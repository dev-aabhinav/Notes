# `server/src/models/Chat.ts`: a conversation (direct or group)

## What this file is for
The shape of a chat in MongoDB: who is in it, how far each member has received and read, the
message counter that orders messages, and a copy of the newest message for the chat list.

```mermaid
erDiagram
    CHAT ||--o{ MESSAGE : "numbered by lastSeq"
    CHAT {
      string type "direct | group"
      string directKey "idA:idB, unique, direct only"
      int lastSeq "atomic counter"
      object lastMessage "preview copy"
      date lastMessageAt "chat list sort key"
    }
    MEMBER {
      ObjectId user
      int lastDeliveredSeq
      int lastReadSeq
    }
    CHAT ||--|{ MEMBER : "members[] (embedded)"
```

## Concepts first used here

### Embedded subdocuments with `_id: false`
`members` is an array of small objects stored **inside** the chat document. `memberSchema` is its
own `Schema` so Mongoose validates each entry, and `{ _id: false }` stops Mongoose from giving every
member its own ObjectId (we identify members by `user`, so an extra id is wasted bytes).
Embedding works because a chat has at most 50 members: the document stays small, and one read
gets the chat and everyone's receipt positions.

### High-water marks (receipts)
Instead of "message 41 is read, message 42 is read..." each member stores one number:
`lastReadSeq = 57` means "I have read everything up to 57". Hostel analogy: the warden doesn't
tick every letter you collected; they note "collected everything up to letter 57". Same for
`lastDeliveredSeq` (arrived on a device, maybe not opened). A 50-person group reading 1,000
messages is 50 small updates, not 50,000 rows (ADR 0021).

### A per-chat counter (`lastSeq`)
Each message takes `lastSeq + 1` through an atomic `$inc` (in `services/chats.ts`). That number
is the message's `seq`, which defines the order everyone sees. Clocks on two servers can disagree
by milliseconds; a counter can't. Unread count is then simple arithmetic: `lastSeq − lastReadSeq`.

### Denormalised preview (`lastMessage`)
The chat list shows each chat's newest message. Looking that up per chat would be one query per
row (the "N+1" problem). Instead, sending a message also copies a tiny summary onto the chat.
Trade-off: two writes per message, and the copy must be kept correct (the send code only
overwrites it with a higher `seq`).

### Partial unique index
`directKey` is unique, but groups have no `directKey`. A plain unique index would treat every
missing value as the same value `null` and allow only one group in the whole database.
`partialFilterExpression: { directKey: { $type: 'string' } }` makes the index (and its uniqueness)
cover only documents where `directKey` is a string.

### Sorted pair keys (`directKeyOf`)
`[a, b].sort().join(':')` gives the same key whichever person starts the chat, so "Asha messages
Ravi" and "Ravi messages Asha" find the same chat. With the unique index, even two simultaneous
"Message" clicks end in one chat: the second insert fails and the code reads the winner's chat.

## Block by block
- **Constants**: 50 members, 60-character names. Exported so Zod schemas use the same numbers.
- **`memberSchema`**: `user`, the two receipt numbers (start at 0 = nothing yet), `joinedAt`.
- **`chatSchema`**: `type`, `name` (groups), `members`, `createdBy`, `directKey`, `lastSeq`,
  `lastMessage` (nested schema, default `null`), `lastMessageAt` (defaults to creation, so a new
  empty chat sorts to the top). `timestamps: true` adds `createdAt`/`updatedAt`.
- **Index `{ 'members.user': 1, lastMessageAt: -1, _id: -1 }`**: "my chats, newest activity
  first". `members.user` indexes a field inside the array (multikey). `_id` breaks ties for the
  cursor (two chats active in the same millisecond).
- **Partial unique `directKey`**: one direct chat per pair.
- **`ChatDoc`, `Chat`**: the document type and the model.

## What would break if removed
- The `directKey` unique index: double-clicking "Message" on two devices could create two direct
  chats between the same people, splitting the conversation.
- `partialFilterExpression`: only one group could ever exist.
- `lastSeq`: no way to order messages reliably or count unread without extra queries.
- `lastMessage`: the chat list would need a query per chat (slow) or show no preview.
- The list index: every chat-list load would scan all chats and sort in memory.
