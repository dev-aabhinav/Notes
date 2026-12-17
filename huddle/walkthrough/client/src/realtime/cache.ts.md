# `client/src/realtime/cache.ts`: merging live data into cached pages

## What this file is for
Small **pure** functions that update cached chat data: insert a message (deduped, in order), find
the highest seq, apply a message to a chat or the chat list, apply a receipt, compute unread.

## Concepts first used here

### Pure helpers, tested alone
They take the data and change it; no Redux, no network. `cache.test.ts` checks them with plain
objects. They **mutate** what they're given because they run inside `updateQueryData`, where the
argument is an Immer draft: mutations are recorded and turned into a new immutable state.

### Dedupe by two keys
The sender receives the same message twice (the ack and the broadcast to their own `user`/`chat`
room), and retries can return it more than once. Before the ack, the server's `id` isn't known,
but the `clientMessageId` is. So a message is "already there" if either key matches.

### Keeping seq order in newest-first pages
History pages are stored newest first (that's how the server returns them). A new message is
inserted before the first item with a lower seq. Usually that is the very front. If a catch-up
page and a live event arrive out of order, the result is still sorted.
If a message is older than everything loaded and older pages still exist on the server, it is
**not** appended (that page will bring it when the user scrolls up; appending would put it in
the wrong place).

### Never backwards
Receipts and counters use `Math.max`: a late, older receipt can't undo a newer one. Same rule as
the server's `$max`.

## Block by block
- **`insertMessage`**: dedupe, create the first page if empty, insert in order; returns whether
  it inserted.
- **`maxSeq`**: highest seq in the cache (0 if none), the catch-up start.
- **`applyMessageToChat`**: raise `lastSeq`, replace the preview if this message is newest, mark
  the sender as having read and received it.
- **`applyMessageToChatList`**: find the chat, update it, move it to the top of the first page;
  returns false if missing (the caller refetches the list).
- **`applyReceipt`**, **`unreadCount`** (`lastSeq − my lastReadSeq`, never below 0).

## What would break if removed
- Dedupe: every message you send would appear twice (ack + broadcast). A mutation check removing
  it made 6 tests fail.
- Ordering: messages could show out of order after a reconnect.
