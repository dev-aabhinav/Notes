# `api/internal/views/metrics.go`

## What this file is for (plain English first)
Gauges for the **ticket office** (M7's view counting): heartbeats handled
and how they went, views counted, tallies copied from the whiteboard to the
ledger, flush batches that worked or failed, how long a flush takes, and a
counter that should stay at zero forever: tallies **lost** because both the
ledger write and the put-back failed.

## Concepts introduced here
- **A metric that should stay 0**: `views_lost_video_days_total` turns the
  at-most-once trade-off of ADR 0027 into something you can alert on.
- **Result labels with fixed values** (`ok`, `no_session`, `error`).

## Block by block
- `streamforge_views_heartbeats_total{result}`,
  `views_counted_total`, `views_flushed_video_days_total`,
  `views_flush_batches_total{result}`, `views_flush_duration_seconds`,
  `views_lost_video_days_total`.
- `heartbeat(result, counted)`: called by `Counter.Heartbeat`.
- `flush(videoDays, took, err, lost)`: called by `flushBatch`.
- Nil-safe like the others; `Counter.Metrics` is an exported field so
  `main` and tests set it.

## Tests
`view_handlers_test.go` (M8 changes) checks counted 2 and flushed 1.

## What would break if removed
Grafana's "Views" row would be empty and a lost flush would be invisible.
