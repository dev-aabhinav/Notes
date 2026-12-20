# `api/internal/httpapi/analytics_handlers.go`

## What this file is for (plain English first)
The noticeboard of what is popular this week (trending, public) and the
director's private box-office report (analytics, owner only).

## Concepts introduced here
- **Fixed choices for ranges** (`days` = 7, 28 or 90): bounded queries and
  readable charts; anything else is a 400, never a 500 or a huge scan.
- **Telling the UI how fresh data is**: `flushIntervalMs` lets the
  dashboard say "new views appear within about 10 s" without hard-coding it.

## Block by block
- `trendingCount = 24`; `handleTrending`: store query → cards (empty list
  when nothing has views: honest).
- `rangeDays(r)`; `dayCount` with the date as `"2006-01-02"`; `days()`.
- `videoStats`, `channelAnalytics`; `handleMyAnalytics`: the logged-in
  user's dashboard.
- `videoAnalytics` with `retention` as a JSON array of 20 counts;
  `handleVideoAnalytics`: not found, invalid id, or not the owner → 404.

## Tests
In `view_handlers_test.go` (`TestTrendingAndAnalytics`).

## What would break if removed
The Trending tab and the dashboards would have no data.

## M9 changes
`handleTrending` now asks `s.trending.get(ctx, load)` instead of the store
directly; `load` is a closure calling `store.TrendingVideos`. Most requests
are answered from the 30 s copy (see `trending_cache.go`). The handler's
comment says the list can be up to the TTL old.
