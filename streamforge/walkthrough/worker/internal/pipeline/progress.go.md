# `worker/internal/pipeline/progress.go`

## What this file is for (plain English first)
While an editor works on a film, they keep a **time sheet**: "fetched the
footage 12:00:01-12:00:01, inspected it 12:00:01-12:00:02, cutting the
copies since 12:00:02, 57% done". This file is that time sheet. Every time
it changes, a copy is handed to the runner, which pins the latest one on
the to-do card (`jobs.progress`) about once a second. The studio reads the
card and draws the live pipeline.

```mermaid
sequenceDiagram
    participant T as transcode.go
    participant K as tracker
    participant R as runner (report)
    participant DB as jobs.progress
    T->>K: step("download")
    K->>R: copy of Progress
    T->>K: step("probe") / probed(1280,720,20s,[240p..720p])
    T->>K: step("encode"), percent(22), percent(57)...
    K->>R: copy each time (runner keeps only the newest)
    R->>DB: at most once a second, fenced by attempt
    T->>K: done()
    R->>DB: final save before Complete
```

## Concepts introduced here
- **Injected clock** (`now func() time.Time`): production passes
  `time.Now`, the test passes a fake clock that ticks one second per call,
  so the expected times are exact. No sleeps, no flaky tests.
- **Defensive copy.** Go slices share their backing array. If the tracker
  handed out `t.p` directly and later appended a step or set `EndedAt`,
  the runner's stored value (marshalled later on another goroutine) would
  change under it: a data race. `send()` copies the slices first.
- **`omitempty`**: fields that are zero are left out of the JSON
  (`percent` only appears during encode).
- **Pointer for "not yet"**: `EndedAt *time.Time` is nil while a step runs,
  which serialises as an absent field, not as year 0001.

## Block by block

### `Progress`
`Step` (the running step, or `"done"`), `Percent` (encode only), what the
probe found (`Width`, `Height`, `Duration` in ms), `Renditions` (planned
after the probe, all made by the one encode step), and `Steps`, the list
of `StepTime{Name, StartedAt, EndedAt}`. Durations are always differences
between two worker-clock times, so a worker clock a few seconds off does
not change them.

### `tracker`
Holds the `runner.Report` callback, the clock and the current Progress.
- `step(name)`: ends the current step (`endCurrent`), appends the new one
  with its start time, resets the percent, sends.
- `percent(p)`: updates and sends (FFmpeg reports about twice a second).
- `probed(...)`: records the probe result and planned renditions; no clock
  reading.
- `done()`: ends the last step and sets `Step = "done"`.
- `endCurrent()`: sets `EndedAt` on the last step if it is still open.
- `send()`: copies `Steps` and `Renditions`, then reports.

If an attempt fails mid-step, the last report has that step without an
`EndedAt`, and the runner's final save keeps it: the studio marks that
step as the one that failed.

## Tests (`progress_test.go`)
See `progress_test.go.md`: fake clock, exact start/end per step, percent
report belongs to the running step, earlier reports were not modified.

## What would break if removed
- The copy in `send()`: a race between the handler goroutine and the
  runner's heartbeat goroutine (`go test -race` would flag it) and
  occasionally a corrupted time sheet.
- `endCurrent` in `step`: steps would never get end times; no durations.

## M8 changes
- **Steps are marked once and feed three things**: the studio's live
  timeline (as before), a **span per step**, and the step-duration metric.
  So the studio page, Jaeger and Grafana always agree on where a step
  starts and ends.
- `step(ctx, name) context.Context`: ends the previous step, starts a span
  **from the caller's ctx** at the tracker's own timestamp, and returns the
  step's context. The work of the step uses that context, so its SQL and S3
  calls appear under it.
  - An M8 bug: the first version started spans from a stored context and
    lost the encode time limit (`EncodeTimeout`) that the caller's ctx
    carried. Taking the ctx as a parameter fixed it.
- `endCurrent` ends the span at the same timestamp and calls `stepEnd`
  (the metrics hook).
- `fail(err)`: records the error on the running step's span, sets status
  Error and ends it **without a metric sample** (a step that failed in 50 ms
  should not make that step look fast).
- `current()`: the running span, for adding attributes (probe results).
