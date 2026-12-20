# `api/internal/httpapi/observe.go`

## What this file is for (plain English first)
The **front desk's clock-in machine**. Every visitor who walks in gets a
fresh job sheet (a span), and when they leave the desk notes the room they
went to (the route), the result (status) and how long it took, both on the
sheet and on the manager's wall (metrics), plus one line in the log book.

```mermaid
flowchart LR
    R[request] --> ID[RequestID]
    ID --> T["traceRequests (otelhttp)<br/>new root span, link to caller"]
    T --> O["observeRequests<br/>times it, then: metrics,<br/>span name = route, log line"]
    O --> REC[Recoverer] --> H[chi routes + handler]
```

## Concepts introduced here
- **Middleware order matters**: `traceRequests` must wrap `observeRequests`
  so the span exists while the log line is written (the log gets the
  trace id) and so otelhttp can read `r.Pattern` afterwards.
- **otelhttp**: OpenTelemetry's `net/http` wrapper: starts a server span
  per request, records method, status, sizes.
- **Public endpoint**: a `traceparent` header from the internet is not
  trusted as our parent (anyone could pick our trace ids or force
  sampling). A new trace starts and only a **span link** points at the
  caller's.
- **Span name from the route pattern**: `POST
  /api/uploads/{videoID}/complete`, never the real path (unbounded names
  are as bad for trace tools as for metrics). otelhttp names the span from
  `r.Pattern` after the handler returns; chi only fills the outer part
  (`/api/uploads/*`), so we set the full chi pattern ourselves.
- **Route label cardinality**: one series per endpoint. Paths that match
  nothing become `unmatched`; under `/api` chi reports the mount's
  catch-all `/api/*`. Both bounded.
- **`WrapResponseWriter`**: lets the middleware read the status and bytes
  the handler wrote.
- **Health probes are not traced**: load balancers call them every few
  seconds and would bury real traces.

## Block by block
- `Metrics`: `streamforge_http_requests_total{method,route,status}` and
  `streamforge_http_request_duration_seconds{method,route}`
  (`telemetry.DurationBuckets`). `observe` is nil-safe.
- `traceRequests(next)`: `otelhttp.NewHandler` with
  `WithPublicEndpointFn(always true)` and `WithFilter` dropping `/healthz`
  and `/readyz`.
- `observeRequests(next)` (replaces M1's `logRequests`): time the handler,
  read the chi route (or `unmatched`), status (0 means net/http's implicit
  200), record metrics, set `r.Pattern` and the `http.route` attribute, and
  log with `InfoContext` (path without query string, route, status, bytes,
  duration, client IP, request id; `trace_id` is added by the handler
  wrapper).

## Tests
`system_handlers_test.go`: `TestRequestMetricsUseRoutePatterns`. The
e2e checks the span name in Jaeger.

## What would break if removed
No API metrics, no request spans (the trace would start at the enqueue
span), and no request log lines.

## M9 changes
- `observeRequests` now keeps the span (`trace.SpanFromContext`) and builds
  the log fields as a slice. If the request carries `X-Load-Test`, the span
  gets attribute `load_test.run` and the log line gets field `load_test`:
  the front desk stamps "REHEARSAL" on the visitor's file. This is how
  load-test traffic can be filtered out of logs and traces.
- New `loadTestRun(r)`: the header value cut to 64 bytes (untrusted input,
  bounded before logging). Tested in `observe_test.go`.
