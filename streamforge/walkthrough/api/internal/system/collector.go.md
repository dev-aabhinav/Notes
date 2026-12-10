# `api/internal/system/collector.go`

## What this file is for (plain English first)
The gauges for the **job board itself** on the manager's wall: cards
waiting, cards being worked on, cards in the failed tray, the oldest
waiting card, editors present. Instead of keeping its own tally (which
would be wrong after a restart, and different on every API copy), the gauge
**looks at the real board every time the inspector walks past**.

## Concepts introduced here
- **Custom collector** (`prometheus.Collector`): `Describe` lists the
  metrics, `Collect` produces values **at scrape time**. Compare counters
  incremented in code: those are push-from-code, this is read-on-demand.
- **Const metrics** (`MustNewConstMetric`): values made fresh each scrape.
- **Desc**: a metric's name, help, label names.
- **"up" metric pattern**: `streamforge_queue_stats_up` is 1 when the read
  worked, 0 when not. On error **only `up 0` is sent**: a missing series is
  honest, a made-up 0 would look like an empty queue and hide an outage.
- **Several instances report the same truth**: each API copy reads the same
  database, so dashboards take `max()` across instances, never `sum()`.

## Block by block
- The five `Desc`s: `streamforge_queue_jobs{state}`,
  `queue_oldest_due_seconds`, `workers_active`, `worker_slots{state}`,
  `queue_stats_up`.
- `QueueCollector{Source, Timeout, Log}`.
- `Describe`: sends all five.
- `Collect`: a context with `Timeout` (a slow database must not hang the
  scrape), `QueueStats`, then the gauges; on error log a warning and send
  `up 0` only.

## Tests
`system_test.go`: `TestQueueCollector` (expected exposition text; with the
source failing, exactly one series).

## What would break if removed
Grafana's queue tiles and the queue-depth graph would be empty.
