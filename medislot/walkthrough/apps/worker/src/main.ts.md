# `apps/worker/src/main.ts`

## Purpose
Entry point of the worker **process**: validate `REDIS_URL`, connect, start
all workers, log failures, and shut down gracefully.

## Why a separate process from the API
- A burst of reminder jobs or a slow email provider can't slow down booking requests.
- Each scales independently (more workers at 9 am reminder time, more API at lunch).
- A crash in a job doesn't take the API down.
Same Docker image, different start command (see `Dockerfile`).

## Block by block
```ts
const { REDIS_URL } = z.object({ REDIS_URL: z.url({ protocol: /^rediss?$/ }) }).parse(process.env);
```
Same fail-fast idea as the API's `env.ts`, kept inline because the worker needs
one variable for now. (M4 will add `DATABASE_URL` and move this into its own file.)

```ts
new Redis(REDIS_URL, { maxRetriesPerRequest: null });
```
BullMQ workers wait for new jobs using **blocking** Redis commands that can sit
for a long time. With a retry limit, ioredis would give up on them and the
worker would crash. `null` = never give up. BullMQ refuses to start without it.
(Opposite of the API, which wants fast failure.)

```ts
worker.on('failed', (job, err) => console.error(...));
```
Log every failed job. M4 replaces this with structured logs and a failed-job view.

### Graceful shutdown
```ts
await Promise.allSettled(workers.map((w) => w.close()));
await connection.quit();
```
`worker.close()` stops taking new jobs and **waits for in-progress jobs to
finish**. Then Redis is closed. The 30 s safety timer is longer than the API's
10 s because a job (e.g. sending an email) can legitimately take longer than an
HTTP request. If a worker is killed mid-job anyway, BullMQ detects the
"stalled" job and gives it to another worker, which is why every job must be
safe to run twice (idempotent), a rule for M4.

## Related tests
The worker logic is tested in `system-worker.test.ts`. The startup/shutdown
wiring was verified manually in M0: start → "worker started: system" →
SIGTERM → "Worker stopped".
