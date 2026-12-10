# `pkg/queue/trace_test.go`

## What this file is for (plain English first)
Proves the job sheet's reference number really is **written on the job
card at the front desk and read back by the editor**, and that a replayed
(retried-by-hand) job starts a fresh sheet.

## Concepts introduced here
- **Span recorder** (`tracetest.NewSpanRecorder`): an in-memory exporter
  for tests; you can list every ended span and inspect parents and kinds.
- **Producer span kind**: the span that puts a message on a queue
  (`enqueue transcode`); the worker's `process` span is a **consumer**.

## Block by block
- `recordSpans(t)`: installs a recording provider and the TraceContext
  propagator, restoring the old ones afterwards.
- `TestTraceContextTravelsWithTheJob`:
  - One upload completed inside a span named like the real request
    (`POST /api/uploads/{videoID}/complete`), one outside any span. The
    first job's `run_at` is set 3 s in the past, the other's an hour
    ahead so it is not claimed first.
  - Claim the request's job: `Waited` is about 3 s; the recorder has an
    `enqueue transcode` span, kind Producer, whose parent is the request
    span; the job's `TraceContext["traceparent"]` starts with
    `00-<trace id>-<enqueue span id>`.
  - Make the other due and claim it: it still has a trace context, but the enqueue span
    is a **root** (its own new trace). Exactly one root enqueue span.
- `TestReplayClearsTheTraceContext`: a dead job replayed has `{}`: a
  replay days later is a new story, not a 3-day-long trace.

## What would break if removed
A refactor of `CompleteUpload` or `Claim` could drop the context, and the
worker's spans would silently become separate traces.
