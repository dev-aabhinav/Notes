# `server/src/models/Message.ts`: one chat message

## What this file is for
A message: which chat, its position (`seq`), who sent it, the sender's idempotency key, text and
an optional image.

## Concepts first used here

### Idempotency key (`clientMessageId`)
"Idempotent" means doing something twice has the same effect as doing it once. The browser makes
a UUID **before** sending. If the network drops after the server saved the message but before the
browser heard back, the browser sends again with the same UUID. The unique index
`{ sender, clientMessageId }` means the second copy can't be inserted; the server returns the
first one instead. Hostel analogy: every letter you hand to the office has a number you wrote on
it; if you hand the same letter twice, the clerk sees the number and says "already posted".

At-least-once sending (retry until acknowledged) + idempotent storage = each message stored
exactly once. That is how chat apps get "exactly once" without a complicated broker.

### Why the index is per sender
Two different people's browsers could (astronomically rarely) make the same UUID. Scoping the
uniqueness to `sender` means only my own ids can collide with mine, and makes it impossible for
someone to "claim" my message by guessing its id.

### `timestamps: { createdAt: true, updatedAt: false }`
Messages are never edited in this app, so only `createdAt` is kept (one less field per message).

## Block by block
- **`MAX_MESSAGE_TEXT = 2000`**: shared with the Zod schema.
- **Fields**: `chat`, `seq` (from the chat's counter), `sender`, `clientMessageId`, `text` (can be
  empty when there is an image), `imagePublicId` (Cloudinary id, `null` for text).
- **`{ chat: 1, seq: -1 }` unique**: serves "newest 30", "before seq N" (scroll up) and "after
  seq N" (catch-up) for one chat, all without sorting in memory. Unique: two messages can never
  share a position, a safety net behind the atomic counter.
- **`{ sender: 1, clientMessageId: 1 }` unique**: the idempotency key.

## What would break if removed
- The `clientMessageId` index: a retry after a lost acknowledgement would store and show the
  message twice.
- The `{ chat, seq }` index: history and catch-up queries would scan the whole collection.
- Its `unique`: a bug in numbering could give two messages the same position silently.
