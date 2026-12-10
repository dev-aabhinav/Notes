# `web/lib/format.test.ts`

## What this file is for (plain English first)
Checks the poster translators with tricky inputs: exactly 1 view, 999,999
views, a time a few seconds in the future, 59.9 seconds.

## Block by block
- `formatDuration`: ms → "m:ss", null → "".
- `formatViews`: "0 views", "1 view", "999 views"; 1,250 → "1.2K",
  12,900 → "12K" (not 13K), 999,999 → "999K" (never "1000K"), 3,450,000 →
  "3.4M".
- `timeAgo`: a fixed `now`; picks the largest whole unit ("1 day ago", not
  "24 hours ago"); a time 5 s in the future → "just now".
- `formatElapsed`: 850 → "850 ms", 12,400 → "12.4 s", 125,000 → "2 min 05 s", -1 → "".

## What would break if removed
Off-by-one and rounding mistakes in labels are easy to make and only
noticed by users; these cost milliseconds to run.

## M7 changes
- Tests for `formatWatchTime` at each unit boundary.
