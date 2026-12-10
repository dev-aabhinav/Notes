# `web/e2e/system-observability.mjs`

## What this file is for (plain English first)
A full **dress rehearsal with the inspectors watching**: a real browser
uploads a film, and the script then checks the lobby board counted it,
pulls the job sheet from the archive (Jaeger) and checks every step is on
it in the right order, checks the manager's wall (Prometheus, Grafana), and
prints where the time went. Its output is what `bench/results/` records.

```mermaid
flowchart TD
    A[open /system: note jobs finished, workers] --> B[sign up, make-admin, upload clip]
    B --> C[wait until ready]
    C --> D[/system counts the job without a reload]
    D --> E["Jaeger /api/v3/traces: find the trace<br/>by video.id on 'enqueue transcode'"]
    E --> F[check shape: request > enqueue > queue wait + process > 6 steps; S3 and SQL spans]
    F --> G[print the breakdown JSON]
    G --> H[Prometheus: 6 step series, succeeded counter, route labels]
    H --> I[Grafana dashboard loads; phone layout; console errors]
```

## Concepts introduced here
- **Testing the telemetry, not only the feature**: tracing that silently
  breaks is only noticed when you need it most, so the e2e asserts the
  trace's shape.
- **Jaeger's API v3** (`/api/v3/traces` with `query.service_name`,
  `query.operation_name`, `query.attributes`, start time range), returning
  OTLP JSON. Jaeger 2 dropped the old `/api/traces` (an M8 surprise: 404).
- **Prometheus HTTP API** (`/api/v1/query`) from the test.
- **Labelled test data**: generated video, a script-made account with a
  per-run email on `example.test`.

## Block by block
- Arguments: video file, API binary (for `make-admin`), screenshot folder.
  Origins can be overridden with `WEB_ORIGIN`, `JAEGER_ORIGIN`,
  `PROMETHEUS_ORIGIN`, `GRAFANA_ORIGIN`. Needs the `.env` variables loaded
  (the `make-admin` call reads `DATABASE_URL`; an M8 run failed without
  them).
- `check(ok, what)` collects failures; the script exits 1 if any.
- Steps as in the diagram; screenshots `system.png`, `jaeger-trace.png`,
  `grafana.png`, `phone-system.png`; `trace-breakdown.json`.
- 17 checks in all.

## What would break if removed
Nothing at run time; the M8 measurements could not be repeated.
