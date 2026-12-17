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
