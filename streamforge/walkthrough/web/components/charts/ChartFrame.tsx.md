# `web/components/charts/ChartFrame.tsx`

## What this file is for (plain English first)
The frame every chart hangs in: a title that says what is shown, a small
caveat line, and a **Show as table** switch. Plus the little tooltip box.

## Concepts introduced here
- **Table view**: a chart is a picture; some people can't see it (screen
  readers), can't tell its colours apart, or want to copy the numbers. The
  table holds the same rows.
- **Title says what it shows, not a conclusion** ("Views per day, last 28
  days (UTC)", not "Views are growing!").
- **`<figure>` / `<figcaption>`**: the semantic HTML for "a picture with a
  caption".
- **Tooltip with `role="status"`**: announced by screen readers; flips left
  near the right edge so it never leaves the chart.

## Block by block
`ChartFrame({title, caveat, table, children})` with `asTable` state;
the table scrolls in its own box (max height 18rem, sticky header).
`Tooltip({x, y, width})`, `pointer-events-none` so it never steals the
hover.

## What would break if removed
Each chart would reimplement these; the numbers would be picture-only.
