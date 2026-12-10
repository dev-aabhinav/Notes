# `apps/api/src/lib/with-timeout.ts`

## Purpose
`withTimeout(promise, ms)`: resolves with the promise's value, or rejects
after `ms` milliseconds, whichever comes first.

**Why:** if Postgres hangs (network black hole), `SELECT 1` might not fail for
a long time. A load balancer asking `/ready` needs a quick answer; "down after
1 s" is far more useful than no answer.

## Block by block
```ts
const timeout = new Promise<never>((_, reject) => { timer = setTimeout(() => reject(...), ms) });
return await Promise.race([promise, timeout]);
```
`Promise.race` settles as soon as the **first** promise settles. `Promise<never>`
says "this never resolves with a value, it can only reject".

```ts
finally { clearTimeout(timer); }
```
If the real promise wins, the timer would still fire later. Clearing it avoids
keeping the event loop busy and leaking timers (thousands of health checks per day).
Note: the original promise is **not cancelled**: JavaScript promises can't be.
The DB query keeps running; we just stop waiting for it.

## Related tests
`health.test.ts`: "treats a hung dependency as down instead of hanging" uses a
promise that never resolves and asserts the response arrives in < 3 s.

## What breaks if you remove…
`clearTimeout`: every successful check leaves a 1 s timer running. Not a
correctness bug, but a leak and it would keep test processes alive.
