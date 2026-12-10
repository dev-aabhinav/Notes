# `apps/worker/src/start.ts` (M8)

## Purpose
`startWorker(env, log)` builds everything a worker needs (Redis connection,
DB pool, queues, notifier, one BullMQ Worker per queue, recurring schedules)
and returns `{ stop() }`. Moved out of `main.ts` so two entry points can share it:
`main.ts` (separate process) and `all-in-one.ts` (inside the API container).

## Notes
- Same code as M4's main.ts, plus the M8 tuning: `drainDelay`,
  `stalledInterval` and the sweep interval come from env (Redis command budget).
- `WORKER_DB_POOL_MAX` (default 5; 3 in production) because total
  connections = API pool + worker pool and must fit the database.
- `stop()`: `worker.close()` waits for in-progress jobs → close producer → DB + Redis → "Worker stopped".

## Pattern name
"Factory returning a handle": no global state, so tests and both entry points control the lifecycle.
