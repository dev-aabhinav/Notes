# `web/app/studio/analytics/page.tsx`

## What this file is for (plain English first)
The director's box-office office: `/studio/analytics`. Pick a range (7, 28,
90 days), see totals, a chart of views per day, and a table of every film.

## Concepts introduced here
- **Filters in one row above the charts**, as toggle buttons with
  `aria-pressed` (a screen reader says "28 days, pressed").
- **Totals computed from the series** shown, so the tiles always match the
  chart.
- **Honest freshness**: "New views appear within about 10 s", from the
  server's `flushIntervalMs`.
- **"Real viewers only"** caveat: load tests (M9) will be labelled and kept
  out of these numbers.
- **A wide table on a phone** scrolls inside its own box (`overflow-x-auto`,
  `min-w-[560px]`) instead of making the whole page scroll sideways.

## Block by block
Logged-out message; `RANGES`; `useApi` keyed on `days` (refetches on
change); tiles; chart; videos table with links to each studio page, a
"(removed)" tag, and "–" for no average.

## What would break if removed
No channel-level analytics.
