# `apps/worker/src/workers.ts`

## Purpose
`createWorkers({connection, processors, prefix, tuning, log})` → one BullMQ
`Worker` per queue, with per-queue concurrency, lock settings and logging.

## How BullMQ keeps jobs safe (learn this well)
- **Lock**: a running job has a lock in Redis for `lockDuration` (30 s); the
  worker renews it while working.
- **Stalled job**: if the process dies (crash, `kill -9`, machine lost), the
  lock isn't renewed. Every `stalledInterval` (30 s), workers look for jobs
  whose lock expired and **move them back to waiting**: another worker runs them.
  This is how a crash loses no work.
- **`maxStalledCount: 1`**: a job that stalls a second time goes to the failed
  list instead: one "poison" job that crashes every worker can't loop forever.
- **Retries**: throw → failed attempt → exponential backoff → after the last
  attempt, failed list (14 days).

*Clinic analogy:* an assistant holding a to-do card must keep saying "still on
it". If they go silent (fainted), the head receptionist puts the card back on
the wall for someone else.

## Concurrency per process
system 2, holds 5, notifications 10 (mostly waiting on network), waitlist 5,
maintenance 1 (whole-table sweeps one at a time). Total parallel work = sum ×
number of worker processes; the DB pool (5) limits actual DB use.

## Events
- `'failed'`: logs "attempt 2/5, will retry" or "→ moved to failed list".
- `'error'`: required. A Node EventEmitter `'error'` with no listener crashes
  the process; a Redis hiccup would kill the worker.

## Tests tune it down
`lockDuration: 1000, stalledInterval: 500` so the crash test recovers in ~1 s.

## M8 change: `drainDelay` in WorkerTuning
Seconds a worker blocks on `BZPOPMIN` when its queue is empty. New jobs wake it
immediately (BullMQ adds a marker), so a long wait costs no latency, only
saves "anything yet?" round trips. Limit we found in BullMQ's source: when a
queue has a *delayed* job pending (our maintenance queue always does: the next
scheduled sweep), BullMQ caps the wait at 10 s. That's most of the remaining ~1.2 commands/s.
