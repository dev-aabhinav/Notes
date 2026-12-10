# `web/components/studio/VideoAnalyticsSection.tsx`

## What this file is for (plain English first)
One film's box-office report on its studio page: three totals, views per
day for 28 days, and the retention curve.

## Block by block
`useApi` on `/videos/{id}/analytics?days=28`; error → alert; loading →
pulse placeholder; then three `StatTile`s, `DailyViewsChart`,
`RetentionChart`. "Average watch per view" shows "–" with no views (no
division by zero).

## What would break if removed
The per-video numbers would only be in the API.
