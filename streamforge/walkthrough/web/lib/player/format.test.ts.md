# `web/lib/player/format.test.ts`

## What this file is for (plain English first)
Checks the display helpers with plain numbers and a fake `buffered` object.

## Block by block
- `formatTime`: 0 → "0:00", 65.9 → "1:05" (floors, never rounds up),
  3725 → "1:02:05"; NaN, Infinity, -3 → "0:00".
- `formatBitrate`: 317519 → "318 kbps", 4886000 → "4.9 Mbps", 0 → "-".
- `qualityLabel`: 1280x720 → "720p", 1080x1920 → "1080p", 0x0 → "?".
- `bufferAhead`: a helper `ranges([start, end], ...)` builds a fake
  TimeRanges. [0–12] at 4 → 8; [0–4],[10–30] at 12 → 18; at 6 (in the gap)
  → 0; nothing buffered → 0; [10.04–20] at 10 → about 10 (the tolerance).

## What would break if removed
Nothing at runtime, but regressions in labels and the stats panel would
only be noticed by eye.
