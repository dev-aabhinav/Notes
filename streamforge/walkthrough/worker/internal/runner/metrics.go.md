# `worker/internal/runner/metrics.go`

## What this file is for (plain English first)
The editing room's gauges on the manager's wall: how many films each
editor finished and how (succeeded, retrying, dead...), how long each took,
how long films sat on the board before someone picked them up, how many are
on desks right now, and how many abandoned films the reaper put back.

## Concepts introduced here
- **Counter**: only goes up (resets to 0 on restart). You never read its
  raw value; you ask Prometheus for `rate()` or `increase()` over a window,
  which handles restarts.
- **Gauge**: goes up and down (`jobs_in_progress`).
- **Histogram**: counts observations into buckets plus a sum and count;
  `histogram_quantile(0.95, ...)` estimates p95 from the buckets.
- **Labels and cardinality**: each distinct label combination is its own
  time series. `kind` and `outcome` have a handful of values; a video id
  label would create one series per video forever ("cardinality
  explosion"), which is what kills Prometheus servers.
- **RED metrics**: Rate, Errors, Duration: `jobs_total{outcome}` gives
  rate and errors, `job_duration_seconds` the duration.
- **Nil receiver pattern**: methods check `m == nil`, so tests and CLI
  tools that never build metrics just pass nil.

## Block by block
- `Metrics` struct: `jobs`, `duration`, `wait`, `inProgress`, `reaped`.
- `NewMetrics(reg)`: names prefixed `streamforge_worker_`; buckets
  `telemetry.JobBuckets` (0.1 s to 30 min).
- `claimed(kind, waited)`: observe the queue wait, `inProgress++`.
- `finished(kind, outcome, took)`: `inProgress--`, count and time the
  attempt by outcome.
- `reap(requeued, dead)`: adds to the reaper counter.

## What would break if removed
The worker rows of the Grafana dashboard (jobs per minute by outcome, job
p50/p95, queue wait) would be empty.
