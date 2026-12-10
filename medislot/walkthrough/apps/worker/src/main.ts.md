# `apps/worker/src/main.ts`

## Purpose
Starts the worker **process**: reads config, opens Redis and Postgres,
creates one BullMQ Worker per queue, registers the recurring schedules, and
shuts down gracefully. All job logic comes from `@medislot/api/jobs`.

*Clinic analogy:* the assistant arriving for their shift: picks up the to-do
lists, pins the daily chores on the wall, and at closing time finishes the
card in hand before leaving.

## Why a separate process from the API?
A burst of 500 reminder emails or a slow provider must never slow down a
booking request. Separate processes can also be scaled separately (2 API, 1
worker). Same Docker image, different start command.

## Block by block
- `loadWorkerEnv()`: validated config (DATABASE_URL, REDIS_URL, horizon, timezone, MAILPIT_URL, EMAIL_FROM).
- `new Redis(url, { maxRetriesPerRequest: null })`: workers block on Redis
  waiting for jobs; BullMQ requires ioredis never to give up on those commands.
- `createDbPool(url, 5)`: small pool; jobs are few and short.
- `createQueues` + `createJobProducer`: jobs queue follow-up jobs (expired
  offer → promote next).
- Email: Mailpit if `MAILPIT_URL`, else console. SMS: always mock.
- `createWorkers(...)` and `registerSchedules(...)` (top-level `await` works in ES modules).

## Graceful shutdown
SIGTERM (platform stopping the container) or SIGINT (Ctrl+C):
1. `worker.close()` on all: stop taking jobs, **wait** for running ones.
2. Close queues, DB pool, Redis.
3. Safety timer: exit after 30 s anyway. The unfinished job's lock then
   expires and another worker re-runs it, which is fine because handlers are idempotent.
`shuttingDown` flag: a second Ctrl+C doesn't start a second shutdown.

## Verified
Smoke run: started worker, booked a slot through the API → `expire-hold` and
`reminder_1h` delayed jobs appeared in Redis; promoting the reminder delivered
an email to Mailpit and a masked mock SMS; Ctrl+C printed "Worker stopped".
Tests: `shutdown.test.ts`, `crash.test.ts`.

## M8 change
Now a thin entry: `startWorker(loadWorkerEnv())` (see start.ts) + its own
SIGTERM handler (30 s safety) calling `worker.stop()`. Used when the worker is a separate service.
