# `apps/api/src/lib/dependencies.ts`

## Purpose
Creates the API's long-lived connections (Postgres pool, Redis client) and the
"check" functions the readiness endpoint uses.

## Concepts
- **Connection pool**: a small set of open DB connections lent to requests and
  returned after use. Clinic analogy: a few phone lines to the lab shared by all
  receptionists, instead of installing a new line for every call.
- **ioredis**: the Redis client library (also used by BullMQ).

## Block by block

```ts
new pg.Pool({ connectionString, max: 10, options: '-c timezone=UTC' })
```
- `max: 10`: at most 10 connections from this process. Free-tier Postgres
  allows only a limited number of connections in total, and more connections
  than CPU cores rarely makes a DB faster.
- `options: '-c timezone=UTC'`: sends a setting to Postgres when each
  connection opens. Every session runs in UTC no matter how the server is
  configured, so `now()` and timestamp output are always UTC. Display in
  Asia/Kolkata happens in the UI. Tested: "confirms the database session runs in UTC".

```ts
new Redis(redisUrl, { maxRetriesPerRequest: 1 })
```
By default ioredis queues commands while disconnected and retries ~20 times.
For a request-handling API we'd rather fail fast: 1 retry, then error. (The
*worker* uses `null`, the opposite, see `apps/worker/src/main.ts`.)

```ts
export type DependencyCheck = () => Promise<unknown>;
export type DependencyChecks = { database: DependencyCheck; redis: DependencyCheck };
```
A check is "a function that resolves if healthy, throws if not". The health
route only depends on this tiny shape, not on `pg` or `ioredis`, which is
why tests can swap in fakes.

```ts
database: () => pool.query('SELECT 1'),
redis: () => redis.ping(),
```
The cheapest possible round trip to each service. `SELECT 1` proves we can get
a connection, authenticate and run a query.

## Related tests
Unit: `health.test.ts` uses fake `DependencyChecks`. Integration:
`health.integration.test.ts` uses the real ones against Postgres/Redis.

## What breaks if you remove…
| Line | Effect |
|---|---|
| `timezone=UTC` | Times would follow the server's zone; a Neon DB in another region shifts every displayed time |
| `maxRetriesPerRequest: 1` | With Redis down, requests hang for seconds before failing |

## M3 change
`createDbPool(url, max = 10)`: the pool size is now a parameter, so the
benchmark can use 20 connections. A pool caps how many queries run at once;
extra requests wait in line for a free connection.

## M4: `pg.types.setTypeParser(1082, v => v)`
Postgres `date` (type id 1082) has no time or zone, but `pg` turned it into a
JS Date at local midnight, which can shift by a day depending on the server's
timezone. Now `wanted_date` stays `'2026-12-11'`, matching `types.ts`.
