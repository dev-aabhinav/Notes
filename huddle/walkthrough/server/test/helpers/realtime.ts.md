# `server/test/helpers/realtime.ts`: a real socket server for tests

## What this file is for
Starts the API exactly like `server.ts` (Express + Socket.IO on one HTTP server) on a random free
port, connects real `socket.io-client` sockets to it, and offers two helpers for waiting on events.

## Concepts first used here

### Why a real port
Supertest calls the Express app in memory, without a network. A WebSocket needs a real TCP
connection, so socket tests listen on **port 0**: the operating system picks any free port, so
test files running in parallel never collide.

### Client options for tests
- `transports: ['websocket']`: skip Socket.IO's long-polling start; one plain WebSocket.
- `forceNew: true`: each call gets its own connection (two "tabs" of the same user are really two).
- `reconnection: false`: a refused connection fails the test instead of retrying forever.

### Waiting for events: `nextEvent` vs `collect`
- **`nextEvent(socket, event, match?, ms = 2000)`**: resolves with the first matching event, or
  rejects after 2 s. Use it to prove something **did** happen. It waits exactly as long as needed.
- **`collect(socket, event, ms = 300)`**: listens for a fixed time and returns everything heard.
  Use it only to prove something **did not** happen (an empty list), or "only once".

Lesson from CI: a receipt test first used `collect` with a 500 ms window to wait for the receipt.
On the slower GitHub runner the receipt arrived after the window and the test failed. Rule: wait
for the thing you expect with `nextEvent`; use fixed windows only for "nothing else arrives".

### Cleanup
`close()` disconnects every client the helper made, then `io.close()` (which also closes the HTTP
server), so test files don't leak open handles.

## Block by block
- **`startRealtimeServer({ limits })`**: `createTestApp()` (fake email/media, real MongoDB),
  `http.createServer`, `attachSocketServer` with the test app's hub and chat service, listen on 0.
- **`connect(token)`**: resolves on `connect`, rejects on `connect_error`.
- **`connectError(token)`**: the reverse: resolves with the refusal message.
- **`nextEvent`**, **`collect`**: described above (they remove their listeners when done).

## What would break if removed
Socket behaviour (auth, delivery, typing, presence) could only be tested by hand in a browser.

## Updated in M6

`startRealtimeServer` accepts `callRingMs` (so the timeout test takes 400 ms) and passes the calls
service to the socket server; `close()` also calls `calls.close()` so no ring timer outlives a test file.

## Updated in M7
- **`REDIS_URL_TEST`** (default `redis://localhost:6379`; CI sets it).
- **New options.**
  - `rateLimits` and `redisNamespace`.
  - With a namespace, the helper makes its own Redis connections and Redis presence: one complete
    "instance".
- **`connect()` waits for `session:ready`**, not just `connect`. Otherwise a test could send before
  the server joined the rooms, which is the same race the client had.
- **`close()`** runs in shutdown order: sockets → calls → `io.close` → `socketHandlersIdle` →
  presence → Redis.
