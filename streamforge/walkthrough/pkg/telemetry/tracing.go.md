# `pkg/telemetry/tracing.go`

## What this file is for (plain English first)
Every film that comes into the studio gets a **job sheet with a reference
number** (the trace id). Everyone who works on it writes on that sheet when
they started and when they stopped (spans). At the end, the sheet tells you
exactly where the time went. This file sets up the sheet printer and the
mail room that sends filled-in sheets to the archive (Jaeger).

```mermaid
flowchart LR
    C[code: tracer.Start / span.End] --> P[TracerProvider]
    P --> S{sampler:<br/>keep this trace?}
    S -- yes --> B[batch span processor<br/>queue in memory]
    B -- every few seconds --> E[OTLP HTTP exporter]
    E --> J[(Jaeger :4318)]
    S -- no --> X[dropped, almost free]
```

## Concepts introduced here
- **Span**: one timed piece of work with a name, start, end, attributes
  and a parent. **Trace**: the tree of spans that share a trace id.
- **TracerProvider**: the factory every `tracer.Start` goes through. Until
  one is installed, OpenTelemetry's global default is a **no-op**: spans
  cost almost nothing and go nowhere. That is how "tracing off" works.
- **Propagator**: how a trace id is written into a header or map and read
  back. We use the **W3C TraceContext** standard (`traceparent:
  00-<32 hex trace id>-<16 hex span id>-<flags>`).
- **OTLP** (OpenTelemetry Protocol): the standard wire format for spans.
  Jaeger, Tempo, Honeycomb, Grafana Cloud all accept it, so the code does
  not care which backend we pick.
- **Exporter**: sends finished spans to the backend (here OTLP over HTTP).
- **Batch span processor**: finished spans go into an in-memory queue and
  a background goroutine sends them in batches. The request never waits
  for the network; if the backend is down, the queue fills and **new spans
  are dropped**, never blocked on.
- **Sampling**: deciding which traces to keep. Read from the standard
  variables `OTEL_TRACES_SAMPLER` / `OTEL_TRACES_SAMPLER_ARG`; the default
  keeps all, and "parent-based" means a child follows its parent's decision
  so a trace is never half-kept.
- **Resource**: attributes describing the process (`service.name`,
  `service.version`), so Jaeger can show "streamforge-api" vs
  "streamforge-worker".
- **Semantic conventions (`semconv`)**: the agreed attribute names; the
  version must match the SDK's (v1.45.0 here, a real bug we hit).

## Block by block
- `SetupTracing(ctx, service, version, getenv)`:
  1. Always installs the TraceContext propagator (needed for the job
     carrier even when nothing is exported).
  2. If neither `OTEL_EXPORTER_OTLP_ENDPOINT` nor the traces-specific one
     is set: return a do-nothing shutdown. Tracing off.
  3. `otlptracehttp.New(ctx)` reads the `OTEL_EXPORTER_OTLP_*` variables.
  4. `resource.Merge(Default, our service name and version)`; a schema URL
     conflict is tolerated.
  5. `NewTracerProvider(WithBatcher(exp), WithResource(res))`, installed
     globally. Returns `tp.Shutdown` so `main` can flush buffered spans on
     exit.
- `getenv` is passed in (not `os.Getenv` directly) so tests can control it.

## Tests
`telemetry_test.go`: `TestTracingIsOffWithoutAnEndpoint`.

## What would break if removed
No spans would ever leave the process; the job carrier would also stop
working because no propagator would be installed.
