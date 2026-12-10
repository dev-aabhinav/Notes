# `web/lib/player/format.ts`

## What this file is for (plain English first)
Small display helpers for the player: turn seconds into "1:05", bits per
second into "850 kbps", a rendition size into "720p", and work out how many
seconds are buffered ahead of the playhead.

## Concepts introduced here
- **`TimeRanges` (`video.buffered`)**: the browser's list of downloaded
  stretches of the video, e.g. [0–42 s] and [90–110 s] after a seek. Each
  has `start(i)` and `end(i)`.
- **Structural typing for testability**: `Ranges` describes only the bits
  we use, so tests pass a plain object instead of a real `<video>`.

## Block by block
- `formatTime`: hours only when needed; NaN, Infinity or negative → "0:00"
  (`duration` is NaN before metadata loads).
- `formatBitrate`: below 1 Mbps in kbps, otherwise one decimal of Mbps;
  invalid → "-".
- `qualityLabel(w, h)`: the **shorter side**, matching the worker's ladder,
  so a portrait 1080x1920 video says "1080p", not "1920p".
- `bufferAhead(buffered, time)`: find the range containing the playhead and
  return `end - time`. A 0.1 s tolerance handles playback sitting a few ms
  before the first buffered frame after a seek. Not in any range → 0.

## Tests (`format.test.ts`, 7 tests)
Minutes and hours; NaN and Infinity guards; kbps/Mbps switch; portrait and
landscape labels; buffer from the playhead; gap and empty → 0; the
tolerance case.

## What would break if removed
- The shorter-side rule: portrait videos show confusing labels that don't
  match the studio or the docs.
- The NaN guard: the time display shows "NaN:NaN" for a moment on every load.
- The tolerance: the stats panel shows 0 s buffer right after seeks.
