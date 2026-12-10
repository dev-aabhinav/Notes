# `apps/api/src/routes/health.ts`

## Purpose
Two endpoints that tell the hosting platform whether the API is OK.

| Endpoint | Question | Checks | If it fails, the platform should… |
|---|---|---|---|
| `GET /api/health/live` | Is the process alive? | nothing | restart the API |
| `GET /api/health/ready` | Can it serve real traffic? | Postgres + Redis | stop sending traffic (don't restart) |

**Clinic analogy:** *live* = "is the receptionist at the desk?". *ready* =
"is the receptionist at the desk AND can they reach the register and the
whiteboard?". If the register is locked away, firing and re-hiring the
receptionist (restart) doesn't help; you just stop sending patients for now.

## Block by block
```ts
async function probe(check): Promise<DependencyStatus> {
  try { await withTimeout(check(), CHECK_TIMEOUT_MS); return 'up'; }
  catch { return 'down'; }
}
```
Turns "resolve / throw / hang" into a simple `'up' | 'down'`. Any error and
any timeout count as down.

```ts
const [database, redis] = await Promise.all([probe(checks.database), probe(checks.redis)]);
```
Both checks start at the same time. Total wait = the slower one (max 1 s), not
the sum (max 2 s). `probe` never throws, so `Promise.all` never rejects.

```ts
const body: ReadinessResponse = { status: healthy ? 'ok' : 'degraded', checks: { database, redis } };
res.status(healthy ? 200 : 503).json(body);
```
`ReadinessResponse` comes from `@medislot/shared`, so a typo in a field name
is a compile error, and the frontend parses the same shape.
**503 Service Unavailable** is the standard "temporarily can't serve" status.
The body still says *which* dependency is down, useful for humans.

## Edge cases (tested)
Both up → 200; DB down → 503 naming database; hung Redis → 503 within ~1 s;
`/live` stays 200 even with both down.

## Related tests
`apps/api/test/health.test.ts`, `apps/api/test/health.integration.test.ts`.

## What breaks if you remove…
| Line | Effect |
|---|---|
| `withTimeout` | A hung DB makes `/ready` hang; platform marks API dead after its own timeout |
| `Promise.all` (sequential awaits) | Worst case 2 s instead of 1 s |
| 503 status (always 200) | Platform keeps sending traffic to an API that can't reach the DB |

## M8 change: `/live` reports the commit
`{ status: 'ok', commit }` where commit = `RENDER_GIT_COMMIT` (set by Render) or `GIT_COMMIT` or `'dev'`.
The CI deploy job polls `/live` until it sees the commit it just shipped
(`scripts/wait-for-deploy.ts`): proof the new code is serving, not just "a deploy started".
