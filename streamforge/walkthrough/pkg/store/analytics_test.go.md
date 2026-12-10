# `pkg/store/analytics_test.go`

## What this file is for (plain English first)
Checks the ledger adds up, that trending favours what is hot now, and that
a creator only ever sees their own numbers.

## Block by block
- Helpers: `today()` (UTC date), `daysAgo(n)`, `apply(...)`.
- `TestApplyViewsAddsUp`: two batches, one video on two days, plus a video
  deleted before the flush. Totals 4 views / 65 s; today's row 3 views /
  55 s; yesterday 1; the 7-day series has 7 entries with zeros; retention
  bucket 0 = 4, bucket 10 = 2. The deleted video did not fail the batch.
- `TestTrendingFavoursRecentViews`: 100 today (score 100), 60 yesterday
  (≈ 42), 150 four days ago (37.5), 1000 ten days ago (outside the window),
  a removed video with 999 (not public), one with no views. Expected order:
  100 today, 60 yesterday, 150 four days ago, and nothing else.
- `TestAnalyticsForOwner`: Alice's two videos and Bob's one. Alice's 28-day
  series sums to 6 (Bob's 100 and Alice's 40-day-old 7 excluded), today 1,
  two days ago 5; the processing video is not listed; a2 (5 in range, 12
  all time) comes first.

(The tests use the real "today", so a run that straddles midnight UTC could
see the database and the test disagree on the date. Rare, and only in
this test.)

## What would break if removed
Decay maths and date windows are easy to get subtly wrong (off-by-one on
"last 7 days", local time instead of UTC); these pin them down.
