# `pkg/telemetry/metrics.go`

## What this file is for (plain English first)
The studio manager has a **wall of gauges** (how many films waiting, how
long each step takes). Prometheus is the inspector who **walks past every
15 s and writes the readings down** (it pulls, "scrapes"). This file builds
the wall (a registry) and opens the side door the inspector uses (the
`/metrics` server on its own port).

```mermaid
flowchart LR
    subgraph Process["API or worker"]
        R[Registry: our counters, histograms,<br/>Go runtime, process]
        M[":9464 or :9465 GET /metrics"]
        A[":8080 public API"]
    end
    P[Prometheus] -- "scrape every 15 s" --> M
    U[Internet] --> A
    U -. "never reaches" .-> M
```

## Concepts introduced here
- **Pull model**: Prometheus fetches `/metrics`; the app just keeps
  numbers in memory. A dead app shows as a failed scrape (`up == 0`).
- **Registry**: the set of metrics one endpoint exposes. Our own instead of
  the global default, so tests get a fresh one and libraries cannot sneak
  series in.
- **Go collector / process collector**: goroutines, GC, heap; CPU seconds,
  open files, memory of the process.
- **Histogram buckets**: a histogram counts observations below each bound
  (`le`). Quantiles (p50/p95) are estimated from them later, so bounds must
  cover the range you care about.
- **Separate metrics port**: `/metrics` shows traffic and internals; on its
  own port it is private by default.

## Block by block
- `NewRegistry()`: registry plus Go and process collectors.
- `ServeMetrics(ctx, addr, reg, log)`: a tiny `ServeMux` with
  `GET /metrics` (`promhttp.HandlerFor`), `ReadHeaderTimeout` (no slowloris),
  shut down when ctx ends. An error is logged, never fatal: losing metrics
  must not stop the service.
- `DurationBuckets`: 5 ms to 10 s for HTTP.
- `JobBuckets`: 0.1 s to 30 min (the encode limit) for jobs and steps.

## What would break if removed
No `/metrics`: Prometheus targets go down, Grafana goes empty.
