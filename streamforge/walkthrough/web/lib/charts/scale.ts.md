# `web/lib/charts/scale.ts`

## What this file is for (plain English first)
Ruler maths for the box-office charts: where to put the tick marks, how to
write the numbers, and how to turn raw retention counts into percentages.

## Concepts introduced here
- **"Nice" ticks**: steps of 1, 2 or 5 × a power of ten (0, 2, 4, 6, not
  0, 1.7, 3.4). Whole numbers only, because there is no half a view.
- **Dates as UTC**: `"2026-12-10"` is parsed and formatted in UTC, or a
  viewer west of Greenwich would see "Dec 9".
- **Retention as a share of starters**: bucket ÷ bucket 0, capped at 100%
  (a viewer who jumps to the middle counts there but not at the start).

## Block by block
- `niceTicks(max, count = 4)`: `[0, 1]` for no data (no division by zero).
- `tickLabel`: full under 10,000; `12K`, `3.4M` above.
- `shortDay`.
- `retentionPercent`: one decimal place; empty when nobody started.

## Tests (`scale.test.ts`)
Round steps reaching the max; whole-number steps and an axis with no
views; label formats; UTC date not shifted; the retention division and
cap; empty without data.

## What would break if removed
The charts would have no axes or labels.
