# `pkg/store/migrations/00006_view_analytics.sql`

## What this file is for (plain English first)
Two additions to the ledger: a page per film recording **how far into it
people watched** (retention), and an index so "last 7 days of views for
every film" (trending) is quick.

## Concepts introduced here
- **Audience retention**: the share of viewers still watching at each point
  of a video. Stored as counts per 5% bucket; the curve is
  `bucket[b] / bucket[0]`.
- **Why a new index**: `views_daily`'s primary key is `(video_id, day)`,
  which answers "this video's days" but not "everyone's last 7 days".

## Block by block
- `video_retention (video_id, bucket smallint 0..19, sessions bigint)`, PK
  `(video_id, bucket)`, cascade on video delete, CHECKs on range and sign.
- `CREATE INDEX views_daily_day_idx ON views_daily (day)`.
- Down drops both.

(M1's schema comment promised "detailed retention data gets its own table
in M7": this is it.)

## What would break if removed
Retention charts would have nowhere to read from; trending would scan the
whole `views_daily` table as it grows.
