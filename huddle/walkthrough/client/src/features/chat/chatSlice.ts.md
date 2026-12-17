# `client/src/features/chat/chatSlice.ts`: real-time state that isn't server data

## What this file is for
Four things the server doesn't hand us as documents: socket connection state, presence of
people, who is typing where, and the outbox of messages not yet confirmed.

## Concepts first used here

### Where each kind of state lives
- **Server data** (chats, messages, notifications): RTK Query cache, patched by socket events.
- **Client/real-time state** (this slice): connection, presence, typing, outbox. These aren't
  "fetched"; they're the result of events, so a normal slice fits.

### Records keyed by id
`presence: Record<userId, ...>`, `typing: Record<chatId, userId[]>`, `outbox: Record<clientMessageId, item>`.
Lookups by id are direct, and Redux state must be plain objects (a `Map` isn't serialisable).

### Outbox lifecycle
`outboxAdded` (status `sending`) → `outboxStatus` (`failed` + error, or back to `sending` on
retry) → `outboxConfirmed` (deleted: the message now lives in the messages cache).
The UI shows outbox items under the real messages with "Sending…" or the error and a Retry button.

### Reset on logout
`extraReducers` → `loggedOut` returns `initialState`: presence, typing and unsent messages belong
to the account that logged out.

## Block by block
`OutboxItem`, `ChatState`, `initialState`, six reducers, the logout reset, exported actions.

## What would break if removed
No "Sending…" state, no typing or presence display, no "Reconnecting…" banner.
