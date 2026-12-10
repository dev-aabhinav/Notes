# `apps/api/src/server.ts`

## Purpose
The API's entry point: read config, open the Postgres pool and Redis client,
build the app, listen on a port, and shut down cleanly on SIGTERM/SIGINT.

**Clinic analogy:** opening the clinic in the morning (unlock the door, switch
on the phone lines) and closing it in the evening: stop letting new patients
in, finish the ones already at the desk, then turn off the lights.

## Block by block

```ts
const env = loadEnv();
```
First thing, before anything connects. A wrong `DATABASE_URL` crashes here with
a readable list of problems instead of failing on the first request.

```ts
const pool = createDbPool(env.databaseUrl);
const redis = createRedis(env.redisUrl);
```
Created **once per process** and shared by all requests. Creating a pool per
request would open a new TCP + TLS + auth handshake every time and quickly hit
the database's connection limit.

```ts
const server = createServer(app);
server.listen(env.apiPort, ...)
```
`app.listen()` would do the same, but holding `server` ourselves gives us
`server.close()` for shutdown, and in later milestones lets other things
attach to the same HTTP server.

### Graceful shutdown
```ts
let shuttingDown = false;
async function shutdown(signal) {
  if (shuttingDown) return;
```
Platforms (Render, Docker, Kubernetes) send **SIGTERM** and wait a few seconds
before force-killing. Ctrl+C sends **SIGINT**. The flag makes a second signal
harmless.

```ts
setTimeout(() => process.exit(1), 10_000).unref();
```
Safety net: if a connection never closes, exit anyway after 10 s. `.unref()`
means "don't keep the process alive just for this timer", so a normal shutdown
isn't delayed by it.

```ts
server.close(async () => {
  await Promise.allSettled([pool.end(), redis.quit()]);
  process.exit(0);
});
```
`server.close` stops accepting new connections and calls back when in-flight
requests have finished. Only *then* do we close the pool and Redis: closing
them first would make the last requests fail mid-way (e.g. a booking
transaction cut off). `allSettled` (not `all`) so one failing close doesn't
skip the other.

## Edge cases
- Invalid env → process exits with the error before opening anything.
- Postgres down at boot → the API still starts; `/ready` reports `down`.
  This is deliberate: the platform keeps the API alive and routes traffic only
  once `/ready` is green, instead of a crash-restart loop.

## Related tests
Not unit-tested (it is the wiring). Covered by the integration test
(`health.integration.test.ts`, same wiring with real services) and by the
manual smoke run in M0: start → `/ready` 200 → SIGTERM → "Shutdown complete".

## What breaks if you remove…
| Line | Effect |
|---|---|
| SIGTERM handler | Platform kills the process mid-request on every deploy |
| `pool.end()` | Connections linger on the DB side until timeout |
| 10 s timer | A stuck connection could block shutdown until force-kill |

## M1 changes
- Creates `db = createDatabase(pool)` and passes `db`,
  `sessions: createSessionStore(redis)` and
  `secureCookies: env.nodeEnv === 'production'` to `createApp`. Local
  development runs on plain http, where a `Secure` cookie would never be sent.
- Shutdown calls `db.destroy()` instead of `pool.end()`: Kysely ends the pool it wraps.

## M4 changes
Creates the BullMQ queues on the existing Redis connection and the producer;
shutdown closes the queues before Redis. The API only **adds** jobs; the worker runs them.

## M7 changes
- Pool size from `DB_POOL_MAX`; lab gets `DB_POOL_MAX − 1` (one connection stays free for the advisory lock).
- `RATE_LIMITS=off` → `createNoRateLimiter()` (local load tests only).
- Builds the search cache (or the no-op one when TTL is 0) and passes it to `createApp`.
- No longer the Docker entry point: `cluster.ts` imports it (once per worker).

## M8 change
Shutdown now awaits `runShutdownHooks()` (the in-process worker finishing its job) before closing DB/Redis; safety timer 10 s → 25 s.
