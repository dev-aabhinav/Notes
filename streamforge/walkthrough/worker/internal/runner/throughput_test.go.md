# `worker/internal/runner/throughput_test.go`

## What this file is for (plain English first)
How fast can the **job board itself** hand out cards and take them back,
if every edit took no time at all? This benchmark pins N cards at once,
starts 1, 4, 16 or 32 editors (each like a separate worker process: own
connection pool, one desk), lets them do nothing for each card, and
divides. It measures the board's own overhead, not transcoding. It found
M9's second problem: with all cards stamped at the same moment, every
pick-up sorted the whole board (fixed by migration 00008).

```mermaid
flowchart LR
  I[INSERT b.N jobs, one statement<br/>same run_at] --> A[ANALYZE]
  A --> T[ResetTimer]
  T --> W1[runner 1] & W2[runner ...] & WN[runner N]
  W1 & W2 & WN --> D{done == b.N?}
  D -- yes --> S[stop runners, wait for last writes,<br/>StopTimer] --> C[check succeeded == b.N] --> R[report jobs/s]
```

## Concepts introduced here
- **Go benchmarks**: `func BenchmarkX(b *testing.B)`, run with `-bench`;
  `-benchtime 10000x` fixes b.N; `-count 3` repeats; `b.ReportMetric` adds
  `jobs/s`; `b.Run` makes sub-benchmarks.
- **`testing.TB`**: the interface both tests and benchmarks satisfy, which
  is why `storetest.New` was changed to take it.
- **Pool per worker**: to model separate processes, not goroutines sharing
  one pool.
- **`atomic.Int64`** counter shared by all runners.

## Block by block
- Doc comment: what is measured and why it is far from production limits.
- Per worker count: fresh database, N stores, insert b.N noop jobs
  (comment: same run_at, like a backfill), `ANALYZE`.
- `noop` handler increments `done`.
- Runners with production defaults (lease 60 s, heartbeat 15 s, idle poll
  2 s; with a backlog nobody idles), `b.ResetTimer`, start each (the test
  helper `start` returns a stop function), poll every millisecond until
  done, stop all (which waits for the last completions to be written),
  `b.StopTimer`.
- Verify every job is `succeeded`, then report jobs/s.

## Results (bench/results/2026-12-19-m9-load-tests.md)
Median jobs/s, before / after 00008: 1 worker 434 / 785; 4: 1,037 / 1,961;
16: 1,390 / 3,574; 32: 1,282 / 3,302.

## What would break if removed
Nothing in production; the queue's capacity and the claim regression would
be unmeasured.
