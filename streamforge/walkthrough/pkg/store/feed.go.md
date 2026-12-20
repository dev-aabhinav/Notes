# `pkg/store/feed.go`

## What this file is for (plain English first)
Every list of videos the product shows comes from here: the home feed, a
channel page, the "related" column next to the player, the creator's own
list in the studio, the studio's pipeline page, and the save behind the
"edit details" form.

Film-studio picture: this is the **programme office**. It prints the
cinema listings (newest films first, one page at a time), the director's
own production sheet (every film in any state, with how far each one has
got through editing), and it is the only desk allowed to change a film's
title on the poster.

```mermaid
flowchart LR
    F[Home feed] --> LV[LatestVideos]
    CH[Channel page] --> CV[ChannelVideos]
    W[Watch page sidebar] --> RV[RelatedVideos]
    S[Studio list] --> MV[MyVideos]
    P[Studio pipeline page] --> PO[PipelineOf]
    E[Edit details form] --> UV[UpdateVideoDetails]
    LV & CV & RV --> C[(videos JOIN channels)]
    MV & PO --> J[(videos + uploads + jobs)]
```

## Concepts introduced here
- **Keyset pagination** (also "seek" or "cursor" pagination). To get the
  next page you say "videos older than the last one I saw" instead of
  "skip 48 rows". See the comment on `Cursor`.
- **OFFSET pagination and its two problems.** `OFFSET 48 LIMIT 24` makes
  Postgres read 72 rows and throw 48 away, so deep pages get slower. If a
  video is published between your page 1 and page 2, everything shifts by
  one and you see a video twice. Keyset has neither problem.
- **Row comparison** `(a, b) < (x, y)`: true when `a < x`, or `a = x` and
  `b < y`. It sorts by publish time and breaks ties by id, so two videos
  published in the same microsecond are still in a fixed order.
- **Tie-breaker column.** Sorting by `published_at` alone is not a total
  order, and a cursor on a non-unique key can skip rows. Adding `id` makes
  every position unique.
- **Sentinel value.** With no cursor we compare against "year 9999 and the
  largest possible uuid", which every row is smaller than, so the same SQL
  serves the first page. One query instead of two.
- **LEFT JOIN.** Keeps the left row (the video) even when there is no
  matching right row (no job yet). The job's columns come back NULL, so
  they are scanned into pointers.
- **`json.RawMessage`.** Bytes that are already JSON. The worker's progress
  is passed through to the browser untouched; the API never needs to
  understand it.
- **Authorisation in the WHERE clause.** `UpdateVideoDetails` only updates
  a row whose channel belongs to the caller. "Not yours" and "does not
  exist" look identical (0 rows), which is what we want.

## Block by block

### `Card` and `cardColumns`
The fields a list needs and nothing more (no description, no storage
keys). `cardColumns` is one string reused by three queries so they can
never drift apart, and `scanCards` scans that exact column order. It
returns an empty slice (not nil) so the JSON is `[]`, never `null`.

### `Cursor` and `cursorArgs`
`Cursor{PublishedAt, ID}` is the last card of the previous page. The
long comment is the interview answer to "why not OFFSET?".
`cursorArgs(nil)` gives the sentinel described above.

### `LatestVideos`
```sql
WHERE v.status = 'ready' AND (v.published_at, v.id) < ($1, $2::uuid)
ORDER BY v.published_at DESC, v.id DESC
LIMIT $3
```
The ORDER BY matches the comparison exactly (same columns, same
direction); if they disagreed, pages would overlap or leave gaps. `$2::uuid`
tells Postgres the type of the parameter, because the sentinel is a string.
The handler passes `limit = 24 + 1` (see `cursor.go`).

### `ChannelVideos`
Same as the feed plus `channel_id = $1`. Migration 00005 adds the index
that holds exactly these rows in exactly this order, so a page is a short
index scan however many videos the channel has.

### `RelatedVideos`
`ORDER BY (v.channel_id = $2) DESC, ...` sorts by a boolean: `true` sorts
after `false`, so DESC puts the same channel's videos first, then everyone
else's newest. No pagination: the sidebar shows 12. This is honest
placeholder logic; a real recommender needs watch data we do not have.

### `StudioVideo`, `JobSummary`, `MyVideos`
The creator's own videos in every status except `abandoned` (an upload
nobody finished: nothing to show). It joins the `transcode` job with a
LEFT JOIN and returns its status, attempts and raw progress, so the studio
list can say "Transcode and package HLS: 57%". Ordered by `created_at`
(when you uploaded it), not `published_at`, because unfinished videos have
no publish time.

### `Pipeline`, `PipelineUpload`, `PipelineJob`, `PipelineOf`
One query joins the video, its channel (for `owner_id`), its upload and
its transcode job. Upload and job are optional, so their columns are
scanned into pointers inside two little anonymous structs and turned into
`*PipelineUpload` / `*PipelineJob` only when present.

Note the comment on `PipelineJob`: `created_at`, `started_at`,
`finished_at` and `run_at` come from the **database clock**; the step
times inside `Progress` come from the **worker's clock**. The UI only ever
subtracts times from the same clock (see GLOSSARY "clock domains").

`PipelineOf` does **not** check the owner; it returns `OwnerID` and the
handler checks it. That keeps the store a plain data layer.

### `UpdateVideoDetails`
`UPDATE ... FROM channels c WHERE ... c.owner_id = $2 AND v.status NOT IN
('removed','abandoned')`. `RowsAffected() == 0` becomes `ErrNotFound`.
Removed videos cannot be edited, so a moderated video cannot be renamed
back into view.

## Tests (`feed_test.go`)
Paging without gaps or repeats (with identical publish times to exercise
the tie-breaker), channel and related ordering, and the pipeline plus
editing rules. See `feed_test.go.md`.

## What would break if removed
- The `id` tie-breaker: videos published at the same instant could be
  skipped between pages.
- `LIMIT` without `+1` in the caller: no way to know if there is a next page
  without a second COUNT query.
- The owner condition in `UpdateVideoDetails`: anyone logged in could
  rename anyone's video.
- The LEFT JOINs (as plain JOINs): videos still uploading would vanish from
  the studio.

## M9 changes
`RelatedVideos` was rewritten after the load test measured it at 2.23 ms
of database CPU per call (the feed costs 0.46 ms). The old query sorted
every ready video by `(channel_id = $2) DESC`, a computed value no index
holds, so it read all 4,999 other videos and sorted them to keep 12.

Now: two small queries glued with `UNION ALL`, each stopping after `$3`
rows in index order, then an outer sort of at most 24 rows:

```mermaid
flowchart LR
  A["part 1: same channel, newest first<br/>videos_channel_ready_idx"] --> U[UNION ALL]
  B["part 2: other channels, newest first<br/>videos_ready_published_idx"] --> U
  U --> O["ORDER BY part, published_at DESC, id DESC<br/>LIMIT $3"]
```

- **Why a `part` column**: SQL does not promise `UNION ALL` returns its
  halves in order, so the order is stated in `ORDER BY`.
- **Why parentheses around each half**: each needs its own `ORDER BY` and
  `LIMIT`.
- The outer `SELECT` lists the seven card columns by name so `scanCards`
  still sees seven columns (`part` is dropped).
- Result: 25 rows read, 0.27 ms in `EXPLAIN ANALYZE`; 0.76 ms of database CPU
  per request in the endpoint run (that includes the video lookup).

`LatestVideos` did not change. An index on `(published_at, id)` was tried
and dropped: it only helped on the broken seed where all videos had the
same publish time (see the M9 summary).
