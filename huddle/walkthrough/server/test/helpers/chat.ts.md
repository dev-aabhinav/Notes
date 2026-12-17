# `server/test/helpers/chat.ts`: shortcuts for chat tests

- **`openDirect(t, a, b)`**: `POST /api/chats/direct` as `a` with `b`'s username; accepts 200 or
  201; returns the chat id.
- **`sendText(t, s, chatId, text, clientMessageId = randomUUID())`**: sends over REST (no socket
  needed) and returns `{ id, seq, clientMessageId }`. Passing the same `clientMessageId` twice is how
  the idempotency tests simulate a retry.

Why helpers: dozens of tests need "two friends with a chat and some messages". Writing the
requests each time would hide what each test is really about.
