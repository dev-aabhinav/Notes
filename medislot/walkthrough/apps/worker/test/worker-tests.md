# `apps/worker/test/*`: worker machinery tests

Real Redis + a separate database `medislot_worker_test` (Vitest runs the API
and worker projects at the same time, so they must not share a database).
`global-setup.ts` creates and migrates it. Each test file uses a **random
queue prefix** (`helpers/harness.ts`) so nothing leaks between runs.
`helpers/appointment.ts` inserts one booked appointment with a single SQL
statement (CTE chain: clinic → users → doctor → slot → appointment).

| File | Proves |
|---|---|
| `pipeline.test.ts` | ping → pong through Redis; unknown job fails after **1** attempt (UnrecoverableError); schedules registered twice → still one each, with cron + tz |
| `retries.test.ts` | email fails twice → job succeeds on attempt 3, waited ≥ 600 ms (200 + 400 backoff), one notification recorded; a job failing every time ends in the failed list with its reason after 4 attempts, `job.retry()` revives it |
| `crash.test.ts` | a worker **child process** starts a reminder (provider hangs), test sends **SIGKILL**; a new worker detects the stalled job, re-runs it; exactly one email and one log row |
| `shutdown.test.ts` | `worker.close()` during a slow (800 ms) send returns only after the job completed |

## The crash test, step by step
1. Queue a reminder. 2. Spawn `fixtures/crashing-worker.ts` (its email sender
prints STARTED and never resolves). 3. Wait for STARTED, check the job is
`active`. 4. `SIGKILL`: no cleanup, like a power cut. 5. Start healthy workers
with `lockDuration 1000, stalledInterval 500`. 6. The job completes; email
sent once; `stalled` event or `stalledCounter` shows recovery happened.
Why a child process? Killing the test's own process would end the test; a
separate process is the only honest "crash".
