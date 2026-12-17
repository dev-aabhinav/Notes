# `server/src/schemas/chats.ts`: Zod rules for chat input (REST and socket)

## What this file is for
Every chat input, whether it arrives as an HTTP body or a socket event payload, is checked here
before any code uses it. Same rules for both doors.

## Concepts first used here

### One schema for two transports
`sendMessageSchema` validates the socket event `message:send`; `sendMessageBodySchema` validates
the REST `POST /api/chats/:id/messages` body. They share `clientMessageIdField` and
`messageTextField`, so "what is a valid message" is defined once.

### `z.uuid()`
The idempotency key must be a UUID (what `crypto.randomUUID()` makes in the browser). Any unique
string would work for the database; requiring a UUID catches client bugs early (sending
`undefined`, an empty string, or a counter that restarts at 1 on every page load and would then
collide with old messages).

### `.default('')` vs `.min(1)`
Over the socket a message is text only, so text must be non-empty (`.min(1, 'Message is empty')`).
Over REST there may be an image instead, so text defaults to `''` and the service checks "text or
image" itself (`EMPTY_MESSAGE`).

### `z.coerce.number()` for query strings
Query-string values always arrive as strings (`?limit=30` gives `"30"`). `coerce` converts first,
then checks it is an integer in range.

### `.refine()` across fields
`before` and `after` mean opposite directions, so the query object is refined: "use one or the
other, not both". A rule about two fields together can't be put on either field alone.

## Block by block
- **`createDirectSchema`**: `{ username }`, reusing the sign-up username rule.
- **`createGroupSchema`**: name 1–60 (trimmed), `memberIds` 1–49 ObjectIds (the creator is the 50th).
- **`clientMessageIdField`, `messageTextField`**: shared building blocks (text trimmed, ≤ 2,000).
- **`sendMessageSchema`**: socket send: `chatId`, `clientMessageId`, non-empty `text`.
- **`sendMessageBodySchema`**: REST send: `clientMessageId`, optional `text`.
- **`receiptSchema`**: `{ chatId, seq ≥ 1 }` for delivered/read.
- **`typingSchema`**: `{ chatId, typing: boolean }`.
- **`presenceQuerySchema`**: up to 200 ids (bounds the work one event can ask for).
- **`messagesQuery`**: `limit` 1–100 (default 30), `before ≥ 1`, `after ≥ 0` (0 = "everything").
- **`readBodySchema`**: `{ seq }` for `POST /:id/read`.

## What would break if removed
- The UUID rule: a buggy client reusing ids would have later messages silently "deduplicated"
  into old ones.
- The 200 cap on presence: one event could ask about a million ids.
- The `before`/`after` refine: a request with both would get an arbitrary half-meaning.
