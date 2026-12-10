# `web/components/charts/ColumnChart.tsx`

## What this file is for (plain English first)
One drawing tool for **"a number per time slot" as columns**. M7 drew views
per day with its own code; M8 needed jobs per minute, so the drawing part
was **pulled out** into this file and both charts use it. The caller says
what the columns are and what their tooltips say; this file draws.

## Concepts introduced here
- **Extract, don't copy**: when a second chart needs the same drawing,
  move the shared part into one component and keep the differences in the
  callers (`DailyViewsChart` is now a thin wrapper). One place to fix
  bugs.
- **Props describe data, not pixels**: each `Column` has `key`, `value`,
  `axisLabel`, `ariaLabel` and `tooltip` lines.
- Re-uses M7's pieces: `niceTicks` / `tickLabel` (round axis numbers),
  `useWidth` (draw at the real width), `ChartFrame` (title, caveat,
  "Show as table") and `Tooltip`.
- **Thin marks**: columns at most 24 px with 2 px of air between them.
- **About six axis labels** whatever the number of columns (60 minutes
  would otherwise be unreadable).

## Block by block
- `Column` type; `H` (200 px plot) and `PAD`.
- `ColumnChart({columns, title, caveat, table})`: width from `useWidth`,
  hover index state, ticks from the largest value, slot and column width,
  `y(v)`, `every` (label spacing).
- SVG: grid lines with tick labels; one `<rect>` per column with a
  transparent, full-height **hit target** (easier to hover than a 2 px
  column) that is focusable (`tabIndex`, `aria-label`) so keyboard users
  get the tooltip too; axis labels every `every` columns.
- The tooltip for the hovered or focused column.

## What would break if removed
Both the jobs-per-minute chart and the daily views chart.
