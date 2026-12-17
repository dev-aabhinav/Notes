# `server/src/routes/chats.ts`: REST endpoints for chats

## What this file is for
HTTP access to chats: list, open direct, create group, get one, history/catch-up, send (mainly
images), mark read, leave. Real-time sending usually uses the socket; these exist for loading
data, catching up after a reconnect, and uploads.

## Concepts first used here

### Why send exists in both REST and the socket
Text is small and frequent: the socket is faster (no HTTP request per message) and gives an ack.
Images are files: multipart upload over HTTP already has size limits, magic-byte type checks
(`optionalImages`) and the per-user upload limit. Socket messages are capped at 64 KB anyway.
Both call the same `chats.send`, so the rules, the `seq`, and the `message:new` broadcast are
identical.

### 201 vs 200 for idempotent creates
`POST /direct` returns 201 when it created the chat, 200 when it already existed.
`POST /:id/messages` returns 200 for a duplicate `clientMessageId`. The status tells the client
(and tests) what happened, while the body is the same either way.

### `req.body ?? {}` with multipart
With multipart, multer fills `req.body` with the text fields. With JSON, Express does. If neither
ran (no body), `req.body` is undefined, so the `?? {}` lets Zod give a proper validation error.

## Block by block
- **`GET /`**: paginated list (`paginationQuery`).
- **`POST /direct`** `{ username }` → 201/200 `{ chat }`.
- **`POST /group`** `{ name, memberIds }` → 201 `{ chat }`.
- **`GET /:id`** → `{ chat }` (404 for non-members).
- **`GET /:id/messages`** with `limit`, `before` or `after` → `{ items, nextCursor }`.
- **`POST /:id/messages`**: `limits.uploads` → `optionalImages('image', 1, jpeg/png/webp/gif)` →
  parse fields → `chats.send` → 201 or 200. GIF is allowed here (not for avatars or posts)
  because people send GIFs in chats.
- **`POST /:id/read`** `{ seq }` → 204.
- **`POST /:id/leave`** → 204.

## What would break if removed
- The upload limiter on messages: unlimited image uploads through chat.
- `optionalImages`: any file type could be sent (the type check lives there).
