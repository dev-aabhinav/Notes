# `api/internal/httpapi/view_handlers_test.go`

## What this file is for (plain English first)
Real HTTP requests through the real server, Redis and Postgres, with the
view counter on a fake clock: the whole path from a heartbeat to the number
on the watch page.

## Block by block
- `flush(t)`: runs a `views.Flusher` once with the store as sink, exactly
  like the API's background loop.
- `viewsInDB(t, id)`; `watch(t, client, id, watched, buckets...)`: start a
  session, then heartbeat in 10 s steps (moving the fake clock), returning
  whether a view was counted.
- `TestViewsAreCountedAndFlushed`: an anonymous client: 20 s → no view; a
  new session of 30 s → view; the same client again (same cookie) → no
  view; the logged-in owner → view. Nothing in Postgres before the flush;
  after it the watch endpoint says 2.
- `TestWatchSessionRules`: not-ready / bad / unknown video → 404;
  heartbeat from another browser or without cookies → 404; negative or too
  much time, too many buckets, unknown field → 400; the `Set-Cookie` is
  `sf_viewer`, HttpOnly, path `/api/videos`.
- `TestTrendingAndAnalytics`: no views → empty trending; after watching,
  the 2-view video ranks first; the dashboard's 7-day series has today = 3
  views and 121 s; bad `days` → 400; the per-video endpoint has retention
  bucket 0 = 2, bucket 19 = 1; Bob 404, anonymous 401.

## What would break if removed
Wiring mistakes (a wrong route, a cookie not set, the owner check missing)
would only show up in the browser.

## M8 changes
- After the existing flow, checks the view metrics:
  `streamforge_views_counted_total` is 2 and
  `streamforge_views_flushed_video_days_total` is 1.

## M9 changes
`TestTrendingAndAnalytics` builds its server with `TrendingCacheTTL = 0`:
it reads Trending before and after recording views in the same second, and
a cached empty list would hide the change. The cache itself is tested in
`trending_cache_test.go`.
