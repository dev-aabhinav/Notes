# `web/components/charts/DailyViewsChart.tsx`

## What this file is for (plain English first)
A column per day: how many tickets were sold each day. Hover or tab onto a
column to see its exact views and watch time.

## Concepts introduced here
- **Choosing the form**: counts per day are magnitude over time with
  discrete days → columns. One series → one colour, no legend.
- **Mark specs**: columns at most 24 px wide with 2 px air between them;
  4 px rounded top, square at the baseline (drawn as an SVG path with two
  quadratic curves); hairline grid in a quiet colour.
- **Colour from CSS variables** (`--chart-series`): a light and a dark
  value, each checked for contrast against its own background with the
  palette validator (results in the M7 summary).
- **Hit area bigger than the mark**: an invisible rect over the whole day's
  slot, so a 2-view column is as easy to hover as a 200-view one; focusable
  with the keyboard and labelled ("Dec 10: 2 views").
- **Label thinning**: about six date labels whatever the range (7, 28 or
  90 days).

## Block by block
Constants `H`, `PAD`; ticks from `niceTicks`; `slot`, `barW`, `y()`;
grid lines and labels; per day: rounded path (only if > 0), hit rect,
maybe a label; baseline; tooltip when hovering.

## What would break if removed
The dashboard and video pages would show totals only.

## M8 changes
- Now a thin wrapper over the new `ColumnChart`: it turns daily rows into
  columns (labels, tooltips, table) and lets `ColumnChart` draw. The M7
  drawing code moved there so the jobs-per-minute chart could share it.
