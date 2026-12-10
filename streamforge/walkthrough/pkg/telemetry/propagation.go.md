# `pkg/telemetry/propagation.go`

## What this file is for (plain English first)
The job sheet has to **travel with the film** from the front desk (API) to
the editing room (worker). Over HTTP the reference number rides in a
header. Our queue is a Postgres table, which has no headers, so we **write
the reference number down** in the job row. This file turns "the current
span" into a small map and back.

```mermaid
sequenceDiagram
    participant API
    participant DB as jobs.trace_context
    participant W as Worker
    API->>API: span "enqueue transcode"
    API->>DB: Inject(ctx) = {"traceparent": "00-abc...-def...-01"}
    W->>DB: claim job, read the map
    W->>W: Extract(map) = ctx whose parent is "enqueue transcode"
    W->>W: spans "queue wait", "process transcode" join trace abc...
```

## Concepts introduced here
- **Context propagation**: carrying the trace id and parent span id across
  a process boundary so the other side's spans join the same trace.
- **Carrier**: anything that holds the text form (an HTTP header map, a
  Kafka header, our jsonb map). `propagation.MapCarrier` adapts a
  `map[string]string`.
- **Remote parent**: a span context that came from elsewhere; new spans
  started from it become its children.

## Block by block
- `type Carrier map[string]string`: a named type so the store and queue
  code can say what the map is for; jsonb stores it as an object.
- `Inject(ctx)`: an empty map, filled by the global propagator. No span in
  ctx means an empty map.
- `Extract(ctx, c)`: returns a context with the remote span as parent. A
  bad or empty map leaves ctx unchanged (the propagator validates ids).

## Tests
`TestCarrierRoundTrip`: inject under a span, extract, check trace id and
remote flag.

## What would break if removed
The worker's spans would start new traces: you would see the API's part and
the worker's part as two unrelated timelines.
