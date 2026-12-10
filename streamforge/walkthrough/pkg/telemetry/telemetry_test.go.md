# `pkg/telemetry/telemetry_test.go`

## What this file is for (plain English first)
Checks the paperwork office: no sheets are mailed when nobody asked, a
reference number survives being written down and read back, and notes get
the number copied on.

## Block by block
- `TestTracingIsOffWithoutAnEndpoint`: `SetupTracing` with an empty
  environment returns a working shutdown, and the TraceContext propagator
  is installed anyway (its field is `traceparent`).
- `TestCarrierRoundTrip`: a recording provider from the SDK, start a span,
  `Inject`, check `traceparent` is there, `Extract` into a fresh context,
  check the same trace id and span id, marked remote. With no span the
  carrier is empty; empty, garbage and all-zero `traceparent` values all
  extract to no valid parent.
- `TestLogLinesCarryTraceIDs`: a JSON handler into a buffer wrapped with
  `WithTraceIDs`; a line logged with the span's context has the ids, one
  without does not. The logger is built with `.With("worker", "w1")`,
  which proves the wrapper survives `With`.

## What would break if removed
A future refactor could silently stop propagation or log correlation;
nothing else would notice until someone needed a trace.
