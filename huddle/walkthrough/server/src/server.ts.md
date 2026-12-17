# `server/src/server.ts`: process entry point

## What this file is for

The file Node actually runs (`node dist/server.js`). It: validates configuration, connects to
MongoDB, wraps the Express app in an HTTP server, starts listening, and shuts down cleanly.

**Hostel analogy.** `app.ts` is the office floor plan; `server.ts` is the caretaker who unlocks the
building in the morning (connect DB, open the doors on a port) and, when the warden rings the
closing bell (SIGTERM), stops letting new students in, lets the ones inside finish their forms,
then locks up.

## Concepts first used here

### The event loop and async/await
**Analogy:** one clerk at the office (Node has one main thread). Instead of standing at the
filing cabinet waiting for a file (blocking), the clerk drops a request slip, serves the next
student, and comes back when the cabinet rings (a callback / resolved promise).
**Technical:** Node runs JavaScript on one thread. I/O (network, disk, database) is handed to the
OS / libuv; when it completes, a callback is queued, and the event loop runs it when the thread is
free. A `Promise` represents a future result; `await p` pauses *this async function* (not the
whole process) until `p` settles, letting the event loop serve other requests meanwhile.
Consequence: CPU-heavy synchronous work (huge JSON.parse, password hashing done synchronously)
blocks *everyone*, which is why we limit body size and use async argon2 in M1.

### Signals
The operating system tells a process to stop by sending a signal. `SIGTERM` = "please stop"
(Docker, Render and Kubernetes send it before a deploy/restart, and kill the process with `SIGKILL`
after a grace period). `SIGINT` = Ctrl+C in a terminal.

## Block by block

```ts
import http from 'node:http';
```
The `node:` prefix marks a Node built-in module (cannot be confused with an npm package called `http`).

```ts
async function main() {
  const env = loadEnv();
  await connectMongo(env.MONGO_URL);
```

- Config is validated **before** anything else. A missing variable stops the process with a clear
  message (fail fast) rather than a confusing crash during the first request.
- We connect to MongoDB **before** listening. If we listened first, the first requests could arrive
  before the database is ready. If the DB is unreachable, `connectMongo` rejects after 5 s
  (`serverSelectionTimeoutMS`), `main()` rejects, and the `.catch` at the bottom exits with code 1,
  so the platform sees a failed start and keeps the old version running.

```ts
  const app = createApp(env);
  const server = http.createServer(app);
```

An Express app is just a function `(req, res) => void`; `http.createServer` turns it into a real
server. We create it ourselves (instead of `app.listen()`, which does the same internally) because
in M5 Socket.IO must attach to **this same server object**: `new Server(server)`. Then REST and
WebSockets share one port, which matters on hosts that expose a single port.

```ts
  server.listen(env.PORT, () => { console.log(...) });
```
Starts accepting TCP connections. The callback runs once the port is bound.

```ts
  const shutdown = (signal: string) => {
    server.close(async () => {
      await disconnectMongo();
      process.exit(0);
    });
    setTimeout(() => process.exit(1), 10_000).unref();
  };
```

- `server.close(cb)` stops accepting **new** connections and calls `cb` once all **existing**
  connections have finished. In-flight requests complete instead of being cut off mid-deploy.
- Then we close the MongoDB pool and exit with code `0` (success).
- The `setTimeout` is a safety net: keep-alive connections or (later) WebSockets can keep the
  server open forever, so after 10 s we exit anyway with code `1`.
- `.unref()` tells Node "don't keep the process alive just for this timer". Without it, the timer
  itself would hold the process open for 10 s even after a clean shutdown.
- `10_000` is just `10000`; underscores are allowed in number literals for readability.
- M5 note: open Socket.IO connections will also need `io.close()` here, or `server.close` waits
  until the 10 s timeout. Added in M5.

```ts
main().catch((err: unknown) => {
  console.error('Failed to start server:', err);
  process.exit(1);
});
```

`main` is async, so it returns a promise. Without `.catch`, a startup failure would be an
*unhandled rejection*; Node would still crash, but with a less clear message. `err: unknown` is the
honest type (anything can be thrown in JS); we only print it.

## Edge cases

| Case | Behaviour | Verified |
|---|---|---|
| Bad / missing env | prints which variable is wrong, exits 1 | manually, M0 (`MONGO_URL=bad node dist/server.js`) |
| MongoDB unreachable at start | exits 1 after 5 s | by design; an automated test arrives with the Docker image in M8 |
| SIGTERM | logs, finishes requests, exits 0 | manually, M0 smoke test |

`server.ts` itself has no unit test: it is thin wiring, and all logic it calls (`loadEnv`,
`createApp`, `connectMongo`) is tested directly.

## What would break if we removed…

| Line | Effect |
|---|---|
| `await connectMongo` before listen | early requests fail with DB errors during startup |
| the SIGTERM handler | each deploy cuts off in-flight requests (Node's default for SIGTERM is to exit immediately) |
| `.unref()` | clean shutdown takes 10 s longer than needed |
| `.catch` on `main()` | startup errors become unhandled rejections with a noisier message |

---

## Updated in M1

- Creates the **logger** right after loading env: `createLogger({ level: env.LOG_LEVEL, pretty: env.NODE_ENV === 'development' })`.
- Creates the **email sender** from config (`createEmailSender(env, logger)`) and passes both into `createApp`.
- Startup/shutdown messages go through the logger (structured JSON in production). The final
  `.catch` still uses `console.error`, because if startup failed, the logger may not exist yet.

---

## Updated in M2
`createApp({ ..., media: createMediaStore(env) })`: Cloudinary if the three variables are set,
else `null` (uploads answer 503, everything else works). This is the only place real Cloudinary is
created; tests never reach this file.

---

## Updated in M3
`media` is created once and shared by the app and the story sweeper:
`const stopSweeper = startStorySweeper(media, logger)`, and `stopSweeper()` runs first on
shutdown. The sweeper lives in `server.ts`, not `app.ts`, because tests build many apps and must
not start timers; tests call `sweepExpiredStories` directly instead.

## Updated in M5: Socket.IO and shutdown
- `buildApp` gives the app, the hub and the chat service. Instead of `app.listen()`, the file now
  calls `http.createServer(app)` itself, because Socket.IO must attach to that same server object
  to share the port: `attachSocketServer(server, { env, logger, hub, chats, presence: createMemoryPresence() })`,
  then `server.listen(PORT)`. (`app.listen` creates the server internally; you'd only get it back
  as its return value, after listening started.)
- **Shutdown** now calls `io.close(callback)`. It disconnects every socket and closes the HTTP
  server too, and the callback runs when that is done; then MongoDB is disconnected and the process
  exits. Calling `server.close()` alone would wait forever: open WebSockets keep the HTTP server
  from finishing its close.

## Updated in M6

Passes `calls` to `attachSocketServer` and calls `calls.close()` during graceful shutdown (clears
ring timers so they don't fire into a closing database connection). Calls in progress are not
ended explicitly: their sockets disconnect, and the other side's disconnect handler or the
liveness check finishes them (ADR 0030).

## Updated in M7: Redis at startup, a careful shutdown

- **Startup.** If `REDIS_URL` is set: `connectRedis`, then `createRedisPresence`, and `redis` is
  passed to both `buildApp` and `attachSocketServer`. Otherwise memory presence and no Redis. The
  "listening" log says which mode it is in.
- **Shutdown order** matters, because each step needs the next one still alive:
  1. stop accepting connections;
  2. `socketHandlersIdle(io)`: wait for disconnect handlers that are still writing presence and
     `lastSeenAt`;
  3. `presence.close()`;
  4. `redis.close()`;
  5. disconnect MongoDB.

  This was found as "Connection is closed" errors in tests: Redis closed while disconnect
  handlers were still publishing.
- **Logger.** Pretty logs only in development AND at a terminal (`process.stdout.isTTY`).
  Containers have no TTY, so they log JSON lines, which log collectors parse. pino-pretty is a dev
  dependency that is not even installed in the production image.
