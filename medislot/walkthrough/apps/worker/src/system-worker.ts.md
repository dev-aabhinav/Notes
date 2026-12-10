# `apps/worker/src/system-worker.ts`

## Purpose
Defines the M0 "system" queue's worker. Its only job, `ping` → `'pong'`,
proves the whole pipeline: a job added to Redis is picked up by a worker and
its result is stored back.

**Clinic analogy:** the queue is the to-do list on the reception wall. A
**job** is one card ("call Mr Rao at 4 pm"). A **worker** is an assistant who
takes the top card, does it, and marks it done or failed.

## Concepts
- **BullMQ**: a job-queue library storing jobs in Redis. Supports delayed jobs
  ("run in 5 minutes"), retries, backoff and a failed list, everything M4 needs.
- **Processor**: the function a worker calls for each job. Its return value is
  saved as the job's result; throwing marks the job failed.

## Block by block
```ts
export async function processSystemJob(job: Job): Promise<string> {
  switch (job.name) {
    case 'ping': return 'pong';
    default: throw new Error(`Unknown system job: ${job.name}`);
```
One queue can carry several job **names**. Unknown names throw on purpose: the
job lands in the failed list where an admin can see it (M6 admin dashboard),
instead of being "completed" while doing nothing.

```ts
new Worker(QUEUE_NAMES.system, processSystemJob, { connection, concurrency: 5 })
```
Starts pulling jobs as soon as it's created. `concurrency: 5` = up to five jobs
in parallel in this process. Fine for I/O-bound work (DB calls, sending email).

The processor is exported separately so it can be unit-tested without Redis if
needed; the M0 test exercises the real thing end to end.

## Related tests
`apps/worker/test/system-worker.test.ts`: real Redis. `ping` resolves to
`'pong'`; an unknown job name rejects with "Unknown system job".

## What breaks if you remove…
| Line | Effect |
|---|---|
| `default: throw` | Unknown jobs silently "succeed"; bugs disappear |
| `concurrency` | Defaults to 1: one slow email blocks everything behind it |
