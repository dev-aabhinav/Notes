# `worker/internal/runner/observe_test.go`

## What this file is for (plain English first)
Checks the editor **continues the front desk's job sheet** instead of
starting a new one, writes the waiting time and its own work on it, and
that the gauges and the "desk busy" signal are right.

## Concepts introduced here
- **Back-dated span**: `trace.WithTimestamp(started - waited)` starts a
  span in the past. The worker did not exist while the job waited, but it
  knows how long it waited (from the database), so it can draw that bar.
- **`testutil.GatherAndCompare`**: gathers the named metric from a
  registry and compares its exposition text with the expected text.

## Block by block
- `TestJobsContinueTheirTrace`:
  - A recording provider; a video enqueued inside a "request" span; its
    `run_at` set 2 s in the past; plus a `broken` job that fails
    permanently, enqueued without a trace.
  - Runner with metrics; waits until both are done.
  - In the request's trace: `enqueue transcode`, `queue wait`,
    `process transcode`, and the handler's `inside handler` span. Wait and
    process are children of enqueue; the handler's span is a child of
    process. The wait lasted about 2 s and ends when processing starts.
    Process is a Consumer span with `job.outcome = succeeded`.
  - The broken job's process span has status Error and outcome `dead`.
  - `streamforge_worker_jobs_total` shows `transcode/succeeded 1` and
    `broken/dead 1`; `Busy()` is back to 0.
- `TestBusyChangesAreSignalled`: a handler that blocks; `BusyChanged`
  fires when the job starts (`Busy() == 1`) and again when it ends
  (`Busy() == 0`). This is the fix for the system page showing "1 of 1
  slot busy" up to 10 s after a job finished.
- Helpers: `videoJobDone`, `attr` (read a span attribute), `keys`.

## What would break if removed
A change to `process` could break the trace's shape or the metrics without
any test failing.
