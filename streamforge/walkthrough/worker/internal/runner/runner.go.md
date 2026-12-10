# `worker/internal/runner/runner.go`

## What this file is for (plain English first)
The editor's routine, as code: take a card, keep initialling it, do the work,
report the result. Repeat. On closing time, finish what you're holding (for a
while), then put it back on the board.

```mermaid
flowchart TD
    A[slot loop] --> B{Claim}
    B -- nothing due --> S[sleep 2 s ± 50%] --> A
    B -- job --> P[process]
    P --> H[handler runs]
    P --> HB[heartbeat every Lease/4]
    HB -- ErrLeaseLost --> X[cancel handler, report nothing]
    H -- nil --> C[Complete]
    H -- error --> F[Fail: retry with backoff or dead]
    H -- cancelled by shutdown --> R[Release]
    C --> A
    F --> A
```

## Types
- `Report func(progress any)`: handlers call it to record progress. It only
  stores the latest value; the next heartbeat writes it. So calling it often
  is cheap (no database write per call).
- `Handler func(ctx, j, report) error`: the contract for job code: be
  idempotent, return when `ctx` is cancelled, wrap unfixable errors with
  `queue.Permanent`.
- `Runner`: settings with defaults (`defaults()` fills zeros). **Go idiom:
  useful zero values**: a caller sets only what it cares about.

## Defaults, and why
| Setting | Default | Why |
|---|---|---|
| Concurrency | 1 | FFmpeg already uses every core; two encodes at once just share the CPU |
| Lease | 60 s | how long a dead worker's job waits before being taken back |
| HeartbeatInterval | Lease/4 = 15 s | three missed beats are survivable (a database blip) |
| PollInterval | 2 s ± 50% | quick pickup; jitter stops many idle workers polling in lockstep |
| ReapInterval | 30 s | dead workers' jobs come back within lease + 30 s |
| ShutdownGrace | 30 s | deploys rarely wait longer before force-killing |
| RetryBase/Max | 10 s / 10 min | see `queue.Backoff` |

## `Run`
Starts `Concurrency` slot goroutines and one reaper goroutine, and waits
for all of them (`sync.WaitGroup`). It returns only after shutdown has fully
finished, which is what lets `main` exit cleanly.

## `slot` and `sleep`
Claim; on error or nothing to do, sleep; otherwise process. `sleep` uses a
`time.Timer` inside a `select` with `ctx.Done()`, so shutdown interrupts the
sleep immediately (a plain `time.Sleep` would delay shutdown by up to 3 s).
`rand.Float64()` from `math/rand/v2`: non-cryptographic randomness, fine for
jitter.

## `reapLoop`
Every 30 s, `Queue.Reap`. Every worker runs one; duplicates are harmless.

## `process`: the core, block by block

### 1. Its own context
```go
jobCtx, cancelJob := context.WithCancelCause(context.Background())
```
**Not** derived from `ctx`. If it were, SIGTERM would cancel every running
job instantly. Instead the job keeps running and shutdown is handled
explicitly.

**Go concept: `context.WithCancelCause`** (Go 1.20+): like `WithCancel`, but
`cancelJob(err)` records *why*, and `context.Cause(jobCtx)` reads it later.
That is how the end of `process` knows whether the handler stopped because of
shutdown (`errShutdown`) or a lost lease (`errLeaseLost`).

### 2. Shutdown grace
```go
stopGrace := context.AfterFunc(ctx, func() {
    t := time.AfterFunc(r.ShutdownGrace, func() { cancelJob(errShutdown) })
    context.AfterFunc(jobCtx, func() { t.Stop() })
})
defer stopGrace()
```
**Go concept: `context.AfterFunc`** (Go 1.21+): run a function when a context
is done; returns a `stop` function to unregister it. Read as: "when the
worker starts shutting down, start a 30 s timer that cancels the job; if the
job finishes first, stop the timer." `defer stopGrace()` unregisters
everything when the job ends normally.

### 3. Heartbeat goroutine
Every `HeartbeatInterval`: read the latest progress (under a mutex, because
the handler's goroutine writes it), call `Heartbeat`.
- `ErrLeaseLost` → `cancelJob(errLeaseLost)`: the handler's context is
  cancelled and it should stop.
- Success → clear the stored progress **unless a newer report arrived
  meanwhile** (compare before clearing). The first version cleared it before
  sending, so a failed heartbeat lost that progress; fixed before commit.
- Other errors (database blip) → log and keep trying. If the blip outlasts
  the lease, the next successful heartbeat finds the lease lost.

`hbDone` is closed when the goroutine exits; `process` waits on it, so no
heartbeat can run after the job is reported.

### 4. Run the handler, then decide
```go
err := r.runHandler(jobCtx, j, report)
cause := context.Cause(jobCtx)
```
Order of the `switch` matters:
1. **Lease lost** → report nothing. Someone else owns the job; any write
   would be refused by fencing anyway, but not even trying is cleaner.
2. **Success** → `Complete`. (Even during shutdown: finished work is kept.)
3. **Cancelled by shutdown** → `Release` (no attempt counted).
4. **Anything else** → `Fail` with backoff; log "will retry" or "dead-lettered".

The final calls use a **fresh** 10 s context, because `ctx` may already be
cancelled (shutdown), and a cancelled context would make the report fail.

### 5. `runHandler`: panics
```go
defer func() {
    if p := recover(); p != nil { err = fmt.Errorf("handler panicked: %v", p) }
}()
```
**Go concept: panic and recover.** A panic (nil map write, index out of
range) unwinds the goroutine and, uncaught, **crashes the whole program**,
killing every other job on that worker. `recover()` inside a deferred
function catches it. `err` is a **named return value**, so the deferred
function can set what the function returns. The panic becomes a normal
failed attempt (`TestPanicDoesNotKillTheWorker`).

An unknown job kind is a permanent failure: no code exists to handle it, so
retrying is pointless.

## What would break if removed
- The separate job context: every deploy would kill running jobs mid-encode.
- The heartbeat: every job longer than 60 s would be reaped and run twice
  at the same time.
- `recover`: one bad file could crash-loop the worker fleet.
- The fresh finish context: jobs that finish during shutdown would never be
  marked done, and would run again.

## M6 changes
Progress used to be saved only with the heartbeat (every Lease/4 = 15 s):
far too coarse for a live view of a job that takes 9 s. Now:
- New `ProgressInterval` (default 1 s). The heartbeat goroutine has two
  tickers. The progress ticker beats **only when there is unsaved
  progress**, so an idle long-running step writes nothing extra; the
  heartbeat ticker beats regardless (the lease must be extended).
- The save logic moved into a `beat(ctx)` helper used by both tickers and
  by the final save. It still clears the pending report only if no newer
  one arrived meanwhile, so each report is written once and none is lost.
- **Final save**: after the handler returns and before `Complete`/`Fail`,
  the runner beats once more with `finishCtx`, so the last report (all
  steps ended, or the step it failed in) is kept. After the job leaves
  `running` the fenced update would no longer match, so it has to happen
  first. Skipped on a lost lease (the job is someone else's) and on
  shutdown (the next attempt starts afresh anyway).
- A progress save also extends the lease; harmless.

Trade-off: up to one extra UPDATE a second per running job. With
`WORKER_CONCURRENCY=1` and a handful of workers that is nothing for
Postgres; at large scale you would batch or move progress to Redis.

## M8 changes
- **Each attempt continues the job's trace.** In `process`:
  - `telemetry.Extract` turns `j.TraceContext` into a parent context.
  - A **"queue wait" span** is started back-dated to `started - j.Waited`
    and ended at `started`: the timeline shows the time the job spent on
    the board, though no worker was running then.
  - A **"process <kind>" consumer span** (attributes job id, kind, video
    id, attempt, worker id) covers the attempt; the handler's context is
    derived from it, so steps, SQL and storage calls nest under it.
  - Both are children of the API's "enqueue transcode" span. A retried job
    has one wait and one process span per attempt, all in one trace.
- **Outcome**: a variable set on every path (`succeeded`, `retrying`,
  `dead`, `released` on shutdown, `lease_lost`, `error`) becomes the span
  attribute `job.outcome` and the metric label; failures call
  `span.RecordError` and set the span's status to Error.
- `finishCtx` uses `context.WithoutCancel(spanCtx)`: the final database
  write must happen even if the job's context was cancelled, and still
  belong to the trace.
- **Logs** carry `trace_id` and `waited_ms` ("job started").
- **Metrics** field (`runner.NewMetrics`): claimed/finished/reap calls.
- **`Busy()`** (an atomic counter of running jobs) and **`BusyChanged`**:
  a channel with a buffer of 1 that gets a non-blocking signal whenever
  Busy changes, so `worker/main.go` refreshes the presence row at once.
  Without it the system page said "1 of 1 slot busy" for up to 10 s after
  a job ended (seen in an M8 screenshot). A nil channel is simply skipped.
- **`tracer()`** is a function, not a stored variable: a stored tracer
  stays tied to the first provider installed, which broke tests run twice
  (`-count=2`).
