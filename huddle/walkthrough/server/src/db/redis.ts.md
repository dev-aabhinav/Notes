# `server/src/db/redis.ts`: connecting to Redis (only when there are several instances)

## What this file is for
Opens the two Redis connections the API needs when it runs as several instances, and offers a
`pingRedis` for the readiness check. If `REDIS_URL` is not set, nothing here is used: one
instance keeps everything in memory.

## Concepts first used here

### Redis in one paragraph
Redis is an in-memory key-value server. It is very fast, because everything sits in RAM. It has
simple data types (strings, hashes, sets...) and **pub/sub**: a client can "publish" a message to
a channel, and every client "subscribed" to that channel receives it. Huddle uses it for three
things:
- the shared intercom between instances (the Socket.IO adapter, built on pub/sub);
- the shared in/out board (presence);
- the shared tally of requests (rate limits).

Hostel analogy: two hostel blocks with separate wardens. Redis is the shared corridor between
them, with the notice board and the wired-together intercoms.

### Why TWO connections
A Redis connection that has run `SUBSCRIBE` enters "subscriber mode": it can then only
subscribe and unsubscribe, not run normal commands. So:
- `client` runs normal commands: GET/SET, HSET, MULTI, PUBLISH;
- `subscriber` only listens.

The adapter needs both: it publishes on `client` and listens on `subscriber`.

### ioredis options, one by one
- **`lazyConnect: true` plus an explicit `await connect()`.** A wrong URL fails at startup with a
  clear error, instead of on the first user request.
- **`retryStrategy`.** After a dropped connection, ioredis retries after 200 ms, 400 ms and so on,
  capped at 2 s. It never gives up.
- **`maxRetriesPerRequest: 3`.** A command that was sent when the connection dropped fails after 3
  reconnect attempts, instead of waiting forever.
- **`enableOfflineQueue: false` (added after the outage drill).** While disconnected, new commands
  fail AT ONCE instead of queueing until Redis returns. Every caller has a fallback: limits fail
  open, presence errors are caught. So failing fast is better than making a user's message wait
  seconds. Measured: during an outage, p95 delivery went from 6.2 s to normal (about 10 ms).
- **An `'error'` listener on each connection.** Without one, ioredis treats reconnect errors as
  unhandled and prints them loudly. With one, they become log warnings.

### The namespace
Every key and channel starts with `<namespace>:`, which is "huddle" by default. Tests pass a random
namespace per test file, so test files running at the same time against one Redis never see each
other's keys or messages.

## Block by block
- **`RedisConnections`**: `{ client, subscriber, namespace, close() }`. One object to pass around.
- **`connectRedis(url, logger, namespace)`**:
  - builds both connections with the same options;
  - attaches the error listeners;
  - connects both in parallel.
- **`close()`**: `quit()` on both. It sends QUIT and waits for pending replies, unlike
  `disconnect()`, which drops them. It uses `allSettled`, so a connection that is already broken
  does not stop the other from closing.
- **`pingRedis(client)`**: a real round trip (`PING` → `PONG`) for `/api/health/ready`. It returns
  false on any error instead of throwing.

## What would break if removed
- One connection instead of two: the adapter's SUBSCRIBE would lock the connection, and presence
  and rate-limit commands would fail.
- `enableOfflineQueue: false`: during a Redis outage every chat message would wait seconds for its
  rate-limit check.
- The error listeners: noisy "Unhandled error event" output on every reconnect attempt.
- The namespace: parallel test files would receive each other's broadcasts and fail at random.
