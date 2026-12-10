# `deploy/observability/grafana/dashboards/streamforge.json`

## What this file is for (plain English first)
The **studio manager's wall of gauges**, saved as a file: 24 panels (5 row headers
and 19 tiles and graphs). It is generated (by a small script, not kept in the repo) and then
committed; the JSON is what Grafana loads.

| Row | Panels |
|---|---|
| Queue and workers | 6 stat tiles in two rows of three: jobs waiting, oldest waiting job, active workers, busy slots (%), dead-lettered jobs, seconds per video minute (1 h); queue depth by state; jobs finished per minute by outcome |
| Where the time goes | pipeline step duration (median, 1 h); job duration and queue wait (p50/p95, 1 h) |
| API | requests per second by route (top 8); latency p95 by route (top 8); 5xx per second |
| Views | heartbeats per second by result; views counted per minute; view flushes |
| Processes | goroutines; heap in use; CPU cores (API and worker) |

A "Traces (Jaeger)" link at the top opens Jaeger (http://localhost:16686).
The screenshot in the bench results shows a 30-minute range picked in the UI.

## Concepts introduced here
- **PromQL basics** used in the panels:
  - `rate(counter[5m])`: per-second increase averaged over 5 minutes
    (handles restarts). `* 60` for per minute.
  - `increase(counter[1h])`: how much it went up in the window.
  - `histogram_quantile(0.95, sum by (le) (rate(x_bucket[5m])))`: p95
    estimated from buckets. Accurate only to the bucket bounds.
  - `sum by (label)`, `topk(8, ...)`.
  - `max(...)` for the queue gauges, because every API instance reports
    the same database numbers; `sum` would multiply them.
- **Stat vs time series panel**: a stat tile for "now", a graph for
  "over time".
- **Two rows of three tiles** (width 8 of 24): an M8 fix, because six tiles
  of width 4 cut their titles off ("Job...").

## Block by block
- `uid: streamforge` (stable link), refresh every 15 s (the scrape
  interval; faster shows nothing new), last 1 hour, UTC.
- Each panel: title, a description (the "i" tooltip), the PromQL target,
  units (s, %, ops), and `gridPos` (x, y, w, h on a 24-column grid).

## What would break if removed
Grafana would have no dashboard; Prometheus would still have the data.
