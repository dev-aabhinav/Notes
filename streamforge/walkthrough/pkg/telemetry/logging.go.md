# `pkg/telemetry/logging.go`

## What this file is for (plain English first)
Every note anyone writes in the studio gets the **job sheet's reference
number copied onto it**. Find an error note, read its number, pull the job
sheet (trace) and see the whole story. This file wraps the logger so that
happens automatically.

## Concepts introduced here
- **slog.Handler**: the part of Go's structured logger that writes records.
  Wrapping it (decorator pattern) adds behaviour without changing callers.
- **Log/trace correlation**: `trace_id` and `span_id` on log lines.
- Only `logger.InfoContext(ctx, ...)` (the *Context variants) passes a
  context, so only those lines can get ids.

## Block by block
- `WithTraceIDs(h)` returns `traceHandler{h}` (embedding: every method not
  overridden goes to `h`).
- `Handle`: if the context holds a valid span context, add `trace_id` and
  `span_id`, then pass on.
- `WithAttrs` / `WithGroup`: must re-wrap. Otherwise `logger.With(...)`
  returns the inner handler and silently loses the ids (a classic slog
  wrapper bug).

## Tests
`TestLogLinesCarryTraceIDs` (also checks `With` keeps it working).

## What would break if removed
Logs and traces would be two worlds: no way from an error line to its
timeline.
