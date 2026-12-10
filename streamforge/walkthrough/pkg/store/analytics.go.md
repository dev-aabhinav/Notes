# `pkg/store/analytics.go`

## What this file is for (plain English first)
The **ledger** side of view counting: writing a batch of tallies from the
whiteboard, ranking what is trending, and reading the numbers back for the
creator dashboard.

## Concepts introduced here
- **`unnest` for batch writes**: pass parallel arrays (`$1::uuid[]`,
  `$2::date[]`, ...) and `unnest` turns them into rows. A batch of 500
  videos is one statement per table instead of 500.
- **Upsert** (`INSERT ... ON CONFLICT (video_id, day) DO UPDATE SET views =
  views_daily.views + EXCLUDED.views`): add to the row if it exists, create
  it if not. `EXCLUDED` is the row we tried to insert.
- **One transaction** (`pgx.BeginFunc`): the daily rows, the totals and the
  retention all commit together or not at all, so `videos.views` always
  equals the sum of `views_daily`.
- **JOIN to skip deleted videos**: a video deleted between the views and
  the flush would make the INSERT violate the foreign key and fail the whole
  batch; joining `videos` simply drops its rows.
- **`UPDATE ... FROM` updates each row once**: if a video appears twice in
  a batch (two days, around midnight), only one of the matching rows would
  be applied. So the batch is summed per video first.
- **Exponential decay** for trending: `views × 0.5^(age/2)`: today's views
  count fully, two days ago half, four days ago a quarter. Half-life is
  the one number that sets "how fast things stop trending".
- **`generate_series` zero-filling**: a row for every day of the range,
  even days with no views, so the chart has a bar (of height 0) for each.
- **UTC dates on both sides**: Redis files counts by UTC day; queries use
  `(now() AT TIME ZONE 'UTC')::date`, independent of the server's time zone.

## Block by block
- `RetentionBuckets = 20`, `ViewDelta`.
- `ApplyViews`: builds the arrays (retention only for non-zero buckets),
  then three statements in one transaction: upsert `views_daily`; update
  `videos` totals from a per-video sum; upsert `video_retention`.
- `TrendingWindowDays = 7`, `TrendingHalfLifeDays = 2.0`; the comment has a
  worked example (100 today beats 150 four days ago).
- `TrendingVideos`: CTE `score` sums decayed views per video in the window
  (`> 0` only), joins ready videos, orders by score then newest. Nothing is
  padded in: no views, no trending.
- `DayCount`, `VideoStats`, `ChannelAnalytics`.
- `dailySeries`: the zero-filled series; `%s` is filled with a fixed
  subquery from this file (never user input), so `fmt.Sprintf` is safe here.
- `AnalyticsFor(owner, days)`: series over the owner's videos; per-video
  rows (ready and removed) with all-time totals and in-range sums, most
  viewed in range first.
- `VideoAnalytics`, `VideoAnalyticsOf(video, days)`: owner id (the handler
  checks it), totals, series, retention array.

## Tests (`analytics_test.go`)
See `analytics_test.go.md`.

## What would break if removed
Counts would never leave Redis; trending and the dashboard would have no
data.
