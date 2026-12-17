# `client/src/realtime/realtime.ts`: the browser's Socket.IO client

## What this file is for
One object per browser tab that owns the socket and connects it to Redux:
- incoming events → patch the RTK Query cache (messages, chat list, receipts) or the chat slice
  (presence, typing);
- outgoing messages → an **outbox** with retries using the same `clientMessageId`;
- every (re)connect → catch up on what was missed, resend unsent messages, refresh presence;
- refused or closed by the server for auth reasons → refresh the token and reconnect.

Hostel analogy: the intercom handset in your room. The office (server) rings it when something
happens. If the line drops, you redial and ask "what did I miss since letter 57?".

```mermaid
stateDiagram-v2
    [*] --> disconnected
    disconnected --> connecting: start() (logged in)
    connecting --> connected: connect → catchUp, flushOutbox, presence
    connecting --> connecting: connect_error TOKEN_INVALID → refresh token, retry (max 3)
    connected --> connecting: network drop (Socket.IO retries with backoff)
    connected --> connecting: "io server disconnect" (token expired) → refresh, connect
    connected --> disconnected: stop() (logged out)
```

## Concepts first used here

### Created outside React, injected for tests
`createRealtime(store, makeSocket)` is plain TypeScript, not a hook. `main.tsx` makes one with
the real socket; tests pass a `FakeSocket`. React only gets it through context. Keeping I/O out
of components makes it testable and means re-renders never create a second socket.

### `auth` as a callback
`auth: (cb) => cb({ token: getToken() })` is called on **every** connection attempt, so a
reconnect uses the current access token, not the one from page load.

### `autoConnect: false`
The socket is created at startup but connects only when `start()` is called (after login is
confirmed). No anonymous connection attempts.

### Patching the cache instead of refetching
`chatsApi.util.updateQueryData('getMessages', chatId, draft => insertMessage(draft, m))` edits the
cached history in place (Immer drafts, as in M4's optimistic likes). Refetching on every message
would reload 30 messages and reset the scroll position. Invalidation (refetch) is used only for
rare events (`chat:new`, someone left) or when the cache can't be patched (a message for a chat
not in the list yet).

### One `receive` for every source
A message can arrive from the ack, the `message:new` broadcast, a catch-up page, or a REST image
upload. All go through `receive`, which removes it from the outbox and inserts it into the history,
chat list and chat header. Dedupe (in `cache.ts`) makes the order and repetition harmless.

### Delivered receipts from the receiving device
When a message from someone else arrives live, this tab emits `message:delivered` ("two ticks").
For catch-up pages, one `message:delivered` with the last seq is sent per page.

### The outbox and retries (at-least-once)
`sendText` creates a UUID, puts the message in the outbox (status `sending`, so the UI shows it at
once), then `deliver`:
- not connected → leave it; the `connect` handler flushes the outbox later;
- `socket.timeout(5000).emitWithAck(...)` waits for the ack up to 5 s; a timeout throws;
- on a timeout, try again with the **same** id (up to 3 attempts), because the first may have
  been stored and only the ack lost. The server returns the stored message rather than a copy;
- an error ack (`ok: false`, e.g. not friends) is final: retrying the same request won't change
  the answer, so it is marked `failed` with the message and a Retry button;
- `inFlight` stops the same item being delivered twice at once (e.g. a reconnect flush while a
  retry loop is running).

### Catch-up after every connect
1. Invalidate `Chats`, `Notifications` and friendship tags (their live events may have been missed).
2. For each chat whose history is in the cache (`selectCachedArgsForQuery`), start from its
   highest seq (`maxSeq`) and fetch `after=N` pages of up to 100 until `nextCursor` is null.
3. `forceRefetch: true, subscribe: false`: always ask the server, and don't keep the result as a
   subscription (`keepUnusedDataFor: 0` throws it away; the messages live in `getMessages`).
Then `flushOutbox()` resends anything still `sending`.

### Re-authentication
- `connect_error` with `TOKEN_INVALID`/`AUTH_REQUIRED`: our middleware refused the token. Call
  `refreshSession` (the same single-flight refresh as REST, ADR 0028), then `socket.connect()`.
- `disconnect` with reason `io server disconnect`: the server closed it on purpose (token expiry
  timer or revoked sessions). Socket.IO does **not** auto-reconnect after that, so we refresh and
  reconnect. If sessions were revoked, the refresh fails and the app logs out.
- At most 3 attempts in a row (`MAX_AUTH_RETRIES`), reset on a successful connect, so a broken
  server can't cause an endless refresh loop.

### Typing expiry
A "typing" indicator is cleared when "stopped" arrives, when a message from that person arrives,
or after 6 s with nothing (the "stopped" event can be lost if their tab closes).

### Optimistic read
`markRead` updates my own `lastReadSeq` in the cache first (unread badge disappears at once),
then emits `message:read`. If offline, the server isn't told; after reconnect the chat list is
refetched with the server's lower value, the conversation's effect sees `lastSeq > myLastRead`
again and marks it read again, so it heals itself.

## Block by block
- **Constants**: 5 s ack timeout, 3 attempts, 6 s typing expiry, 3 auth retries.
- **`createBrowserSocket`**: `VITE_SOCKET_URL` or same origin; `autoConnect: false`; `auth` callback.
- **`receive`**, **`patchChat`** (one recipe applied to the single-chat cache and the list cache).
- **Event handlers**: `message:new`, `chat:new`, `chat:removed`, `chat:member_left`, `receipt`,
  `typing`, `presence`, `notification:new` (invalidate → list and badge refetch),
  `friends:changed` (invalidate friendship tags).
- **Lifecycle**: `connect`, `disconnect`, `connect_error`, `reauthenticate`, `catchUp`.
- **Sending**: `deliver`, `flushOutbox`, `fetchPresence`.
- **Returned API**: `start`, `stop`, `sendText`, `retry`, `received`, `setTyping`, `markRead`,
  `watchPresence` (remembers ids, so presence is asked again after each reconnect).

## What would break if removed
- The same `clientMessageId` on retry: a lost ack would create a duplicate message.
- Catch-up: anything sent while you were offline or reconnecting would be missing until reload.
- The `io server disconnect` branch: after 15 minutes the socket closes and never comes back.
- `inFlight`: double sends on reconnect (harmless thanks to the server, but wasted).
- The auth retry cap: a misconfigured server could trigger refresh requests forever.

## Updated in M6: keeping the socket's token fresh

### Why
The server closes a socket when the token it was opened with expires (15 minutes). For chat,
reconnecting is harmless. For a call it isn't: the call is bound to the socket id, and a
reconnect gets a new one, so the call would drop.

### How
- **`tokenExpiry(token)`** decodes the JWT's middle part (base64url → JSON) and reads `exp`.
  Reading a JWT needs no key; only **verifying** it does, and that is the server's job. A JWT is
  signed, not encrypted: never put secrets in one.
- **`scheduleRefresh()`** sets a timer for 60 seconds before expiry that calls `refreshSession`
  (the same single-flight refresh REST uses after a 401).
- **`store.subscribe(...)`**: whenever the access token in Redux changes (this timer, or a REST
  refresh), and the socket is connected, emit `auth:refresh { token }` and re-schedule.
  `lastToken` makes sure each new token is sent once.
- On `connect`: the handshake just used the current token, so remember it and schedule.
- `stop()` clears the timer (logout).

### What would break if removed
Every call would be cut when either person's token expired, at most 15 minutes in.

## Updated in M7: catch-up on `session:ready`
- **The split.** `connect` now only flushes the outbox; the server queues those sends until setup
  is done. The catch-up and the presence fetch moved to `session:ready`.
- **Why.** On `connect` the server has not yet joined the socket to its chat rooms. A message
  stored after the catch-up query but before the join was missed by both. Waiting for the server's
  "ready" closes the gap, because anything stored later is delivered live.
- **Bonus.** After a Redis outage the server sends `session:ready` again, and the same code fetches
  what other instances could not deliver.
