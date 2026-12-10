# `worker/internal/pipeline/progress_test.go`

## What this file is for (plain English first)
Checks the editor's time sheet with a stopwatch we control: each reading of
the clock moves exactly one second forward, so we know exactly what every
start and end time must be.

## Concepts introduced here
- **Fake clock**: `clock := func() time.Time { tick++; return start + tick s }`.
  Deterministic and instant, unlike `time.Sleep`.

## Block by block
`TestTrackerRecordsStepTimes` runs `download`, `probe`, `probed(...)`,
`encode`, `percent(40)`, `done()` and checks:
1. The last report: step `done`, percent 0, three steps, width 1280,
   duration 60000 ms, two renditions.
2. Each step's start and end: download +1/+2 s, probe +3/+4 s, encode
   +5/+6 s (`probed` reads no clock, which is why there is no gap for it).
3. The second-to-last report (the percent one) is still on `encode`, 40%,
   with no end time yet.
4. The very first report still has one open step: later changes did not
   leak into it (the defensive copy works).

## What would break if removed
Nothing at runtime; but a change to the tracker could silently produce
wrong timings in the studio with nothing to catch it before a real run.

## M8 changes
- Calls now pass a context: `tr.step(context.Background(), "download")`.
- `TestStepsBecomeSpansAndMetrics`: with a recording provider and a fake
  clock, steps become spans with exactly the tracker's start and end
  times; `stepEnd` gets each finished step's duration; `fail` marks the
  running span as an error and records no duration for it.
