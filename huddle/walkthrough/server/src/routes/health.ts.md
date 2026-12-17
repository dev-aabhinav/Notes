# `server/src/routes/health.ts`: liveness and readiness checks

## What this file is for

Two endpoints that machines (Render, Docker, the M7 load balancer) call to decide whether this
instance is alive and whether it should receive traffic.

**Hostel analogy.** Two questions the warden asks the office: "Is anyone at the desk?" (liveness)
and "Can you actually process forms right now? Is the records room phone working?" (readiness). If
nobody is at the desk, replace the clerk (restart). If the records phone is dead, a new clerk won't
help, so stop sending students there until it's fixed (stop routing traffic).

## Concepts first used here

### Express Router
`Router()` creates a mini-app with its own routes, mounted at a prefix in `app.ts`. It keeps each
feature's routes in its own file.

### HTTP status codes used
`200 OK`; `503 Service Unavailable`, which means temporarily unable to handle the request. Load
balancers and platforms understand 503 as "not ready".

## Block by block

```ts
healthRouter.get('/', (_req, res) => {
  res.json({ status: 'ok', uptimeSeconds: Math.round(process.uptime()) });
});
```
- `_req`: we don't use the request; the underscore tells readers and ESLint it's intentionally unused.
- No database call: liveness must not depend on the DB, or a DB outage would make the platform
  restart every API instance in a loop, which fixes nothing.
- `process.uptime()` (seconds since start) is handy for spotting restart loops.

```ts
healthRouter.get('/ready', async (_req, res) => {
  const mongoOk = await pingMongo();
  res.status(mongoOk ? 200 : 503).json({ status: ..., checks: { mongo: ... } });
});
```
- An `async` handler. In Express 5, if it threw, the error would go to `errorHandler` automatically.
- `checks` is an object so more dependencies (Redis in M7) can be added as extra keys.

## Tests (`test/health.test.ts`)

| Case | Expectation |
|---|---|
| liveness | 200, `status: 'ok'`, numeric uptime |
| readiness with DB up | 200 `{ status: 'ready', checks: { mongo: 'up' } }` |
| readiness with DB down | 503, `checks.mongo: 'down'` |

## What would break if we…

| Change | Effect |
|---|---|
| made liveness ping the DB | a DB outage triggers restart loops of healthy API instances |
| returned 200 when the DB is down | the load balancer keeps sending users to an instance that can only fail |

## Updated in M7: Redis in readiness

`healthRouter` became `createHealthRouter({ redis })`, a factory: the router now needs a
dependency. If the instance is configured with Redis, readiness also pings it and returns 503 if
it is down, because without Redis presence and shared limits break. Without Redis configured, the
`redis` check is simply absent. Liveness is unchanged: a Redis outage should not make the platform
restart a healthy process, since restarting would not help.
