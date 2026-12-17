# `server/src/realtime/socket.ts`: the Socket.IO server

## What this file is for
Attaches Socket.IO to the same HTTP server as the REST API, authenticates each connection,
joins it to its rooms, records presence, and handles every client event (send, delivered, read,
typing, presence lookups).

```mermaid
sequenceDiagram
    participant B as Browser
    participant M as io.use (auth middleware)
    participant C as connection handler
    participant D as MongoDB
    B->>M: handshake { auth: { token } }
    M->>M: verify JWT, set expiry timer
    M-->>B: refused (AUTH_REQUIRED / TOKEN_INVALID) or accepted
    M->>C: connection
    C->>C: presence.connect (before any await)
    C->>D: chatIdsOf(user)
    C->>C: join user:<id>, chat:<id>...
    C-->>B: friends get "presence: online" (first socket only)
    B->>C: message:send ... (handlers wait for setup first)
```

## Concepts first used here

### WebSocket and Socket.IO
HTTP is "ask, get one answer". A **WebSocket** is a connection that stays open so either side
can send at any time. **Socket.IO** is a library on top: it starts with HTTP long-polling and
upgrades to WebSocket, reconnects automatically, adds named events, acks, rooms, and a heartbeat
(ping/pong) that detects dead connections. Hostel analogy: REST is going to the office window;
Socket.IO is the intercom in your room, and the heartbeat is the warden checking the line still works.

### Same server, same port
`new Server(httpServer, ...)` shares the HTTP server Express uses. Socket.IO handles requests to
`/socket.io/...` and leaves the rest to Express. One port, one deployment, one TLS certificate.

### Handshake middleware (`io.use`)
Runs once per connection, **before** the `connection` event. Calling `next()` lets it in;
`next(new Error('TOKEN_INVALID'))` refuses it, and the client gets a `connect_error` with that
message. The token is read from `socket.handshake.auth.token` (sent by the client in the
handshake body), not from the URL (URLs land in logs) or a cookie. Hostel analogy: showing your
ID card to the warden before you get an intercom line.

### An expiry timer per socket
A socket can stay open for hours, but the token that authenticated it lasts 15 minutes. So the
middleware sets `setTimeout(disconnect, exp − now)`. When the token would have expired, the
server closes the socket; the client refreshes its token (needs a valid refresh cookie) and
reconnects. A user whose sessions were revoked can't get a new token, so they're cut off.
`unref()` stops the timer from keeping the process alive; it is cleared on disconnect.

### "Ready" promise: register handlers synchronously, run them after setup
Joining rooms needs a database read (which chats is this user in?). If handlers were registered
**after** that `await`, an event arriving in between would be lost (no listener yet). So:
1. start setup as a promise (`ready`),
2. register every handler immediately,
3. each handler does `await ready` first.
Events are never dropped and never run before the socket is in its rooms.

### Presence counted before the first await (a race found by CI)
`presence.connect` is called first thing in setup. Originally it came after the database read.
On a slow CI machine a test opened tab 2 and closed tab 1 at once: tab 1's disconnect ran while
tab 2 was still reading the database, saw zero connections and told friends "offline". Counting
first closes that gap. The test now fails if the order is reverted (checked by adding an
artificial delay).

### A wrapper for every event (`on`)
`on(event, schema, handler)` does the same four things for each event: wait for `ready`, parse the
payload with Zod, run the handler, reply through the ack (if the client sent one) with
`{ ok: true, ...result }` or an error. `toAckError` maps errors: `AppError` → its code;
`ZodError` → `VALIDATION_FAILED` with the first issue; anything else → logged and answered as
`INTERNAL` (no internals leak). An event without an ack that fails is just logged.

### Rate limit per user (fixed window)
`createMessageLimiter`: per user, a window start time and a count. If 10 s have passed, start a new
window; otherwise count up and allow while `count ≤ 30`. Simple and cheap; the weakness of fixed
windows is a burst at the boundary (30 at the end of one window + 30 at the start of the next).
Fine for spam protection. It is in memory and per instance, like the REST limits. Note: the map
keeps one small entry per user who ever sent a message since the process started; acceptable at
this scale, and an M7/M9 Redis version would expire entries.

### `socket.to(room)` vs `io.to(room)`
`io.to(room).emit` reaches everyone in the room. `socket.to(room).emit` reaches everyone **except
this socket**. Typing uses the latter so you don't see your own "typing...".

### `maxHttpBufferSize`
The largest single message a client may send: 64 KB. Text is at most 2,000 characters; images go
over REST. Without it the default is 1 MB, so a client could make the server parse large junk.

## Block by block
- **`SocketLimits`, `DEFAULT_SOCKET_LIMITS`**: 30 messages / 10 s (tests pass smaller limits).
- **`createMessageLimiter`**, **`toAckError`**: described above.
- **`attachSocketServer(httpServer, deps)`**: creates the server with CORS = `CLIENT_ORIGIN`,
  `serveClient: false` (the client bundles its own copy), 64 KB buffer.
- **`io.use`**: auth + expiry timer.
- **`io.on('connection')`**: `ready` (presence, user room, chat rooms, "online" broadcast; on
  failure log and disconnect), then handlers:
  - `message:send`: rate limit → `chats.send` → ack `{ message }`. The ack **is** the sender's
    delivery confirmation; the broadcast happens inside the service.
  - `message:delivered` / `message:read`: `chats.markReceipt` (no-op if not forward).
  - `typing`: relay only if `socket.rooms` contains the chat room (membership without a DB call).
  - `presence:get`: filter the asked ids to my friends, read their `lastSeenAt`, ask the presence
    store whether each is online.
  - `disconnect`: after `ready`, if this was the last socket: store `lastSeenAt`, broadcast offline.
- **`broadcastPresence`**: load my friend ids, `hub.toUsers(friends, 'presence', ...)`.
- **`hub.attach(io)`**: from now on, services' pushes go out.

## What would break if removed
- `io.use` auth: anyone could connect and, with chat ids, receive nothing (rooms are server-joined)
  but still send events under no identity: every handler would crash or misbehave.
- The expiry timer: a stolen or revoked session keeps a live socket for as long as the tab is open.
- `await ready` in handlers: a message sent in the first milliseconds could run before the
  socket joined its rooms, and typing checks would wrongly fail.
- The room check on typing: anyone could show "typing..." in any chat whose id they know.
- Zod parsing: a payload like `{ seq: "1e9" }` or an object instead of a string reaches queries.
- The limiter: one script could send thousands of messages a second.

## Updated in M6: calls and `auth:refresh`

### The expiry timer moved into the connection handler
Before M6 the handshake middleware set the timer. Now the middleware only stores
`socket.data.expiresAt`, and the connection handler owns a `scheduleExpiry()` function, because
the timer must be **movable**: `auth:refresh` replaces the token and pushes the expiry later.
The disconnect handler clears it.

### `auth:refresh`
The client sends a new access token on the open socket about a minute before the old one
expires. The handler verifies it with the same function as the handshake
(`verifyAccessTokenClaims`), refuses a token for a different user (`WRONG_USER`, 403: a token
must never move a connection to another identity), stores the new expiry and re-schedules the
timer. Why: reconnecting gets a **new socket id**, and a call is bound to socket ids, so a
reconnect every 15 minutes would cut every call. The rule "a socket never outlives its token"
still holds: if the client stops refreshing (logged out, session revoked), the timer fires.

### A reusable window limiter
`createMessageLimiter` became `createWindowLimiter(max, windowMs)` returning `{ allow, forget }`,
used twice: messages per **user** (30 / 10 s) and call signals per **socket** (200 / 10 s, a call
needs a few dozen). `forget(socket.id)` on disconnect keeps the map from growing with every socket
that ever connected.

### Call handlers
`call:invite`, `call:accept`, `call:decline`, `call:hangup`, `call:signal` go through the same
`on(event, schema, handler)` wrapper (validate, run, ack). They pass `socket.id` to the service
because the call is tied to this exact tab. On disconnect, `calls.socketGone(socket.id)` ends any
call this tab was in (errors are logged, never thrown, so presence cleanup still runs).

### What would break if removed (M6 parts)
- `auth:refresh`: every call drops when the caller's or callee's token expires (≤ 15 minutes).
- The `WRONG_USER` check: someone could attach their token to another person's open socket
  (only possible from that person's browser, but there is no reason to allow it).
- The signal limiter: someone in a call could flood the other browser through our relay.
- `socketGone` on disconnect: closing a tab mid-call would leave the other person in a call with
  nobody until the liveness check ran.

## Updated in M7: Redis adapter, shared message limit, session:ready, Redis outages

- **The adapter.** `io.adapter(createAdapter(pub, sub, { key: '<ns>:socket.io' }))` makes
  `io.to(room).emit`, `fetchSockets`, `socketsJoin` and `disconnectSockets` work across instances.
  Hostel analogy: the intercoms of both blocks are wired together.
- **`WindowLimiter.allow` became async.** The message limit can now live in Redis:
  - `SET key 0 PX window NX`, then `INCR`, in one MULTI. NX means "only if it doesn't exist", so
    the window starts at the first message.
  - It fails open, and logs through `throttledWarn` (once per 10 s with a skipped count, not 1,000
    lines a second).
  - The call-signal limit stays in memory: it is per socket, and a socket lives on one instance.
- **`session:ready`.** It is emitted after the socket has joined its user and chat rooms, before
  the presence broadcast. The client starts its catch-up on it. This fixed a real race from M5:
  catch-up on `connect` could run before the joins, so a message stored in that gap was missed by
  both catch-up and live delivery. Mutation check: emitting it earlier made the server test fail.
- **Tracking disconnect work.** Each disconnect handler's promise goes into a `pending` set (in a
  WeakMap keyed by the server). `socketHandlersIdle(io)` waits for all of them; shutdown and tests
  call it before closing Redis.
- **`withSafePublish` (after the outage drill).** The Redis adapter publishes every broadcast
  fire-and-forget. When Redis is unreachable each publish rejects, nothing catches it, and Node
  ends the process on an **unhandled promise rejection**. Both instances crashed in the drill. The
  fix wraps the client in a **`Proxy`**, an object that intercepts property access:
  - `publish` gets a `.catch` that logs (throttled) and returns 0;
  - every other method is bound to the real client, because ioredis keeps its state on `this`.
- **Recovery after an outage.** The client emits `close` when the connection drops and `ready` when
  it is back. On `ready` after a `close`:
  1. `presence.restore(all local sockets)`;
  2. tell friends about users who are back online;
  3. `io.local.emit('session:ready')`, so every open client runs its catch-up and fetches what
     other instances could not deliver meanwhile.

  `io.local` means "only this instance's sockets".

What would break: without the safe publish, a Redis blip kills every instance. Without recovery,
cross-instance messages from the outage stay unseen until a page reload.
