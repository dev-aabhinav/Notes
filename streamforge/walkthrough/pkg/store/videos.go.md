# `pkg/store/videos.go`

The public `Video` type and the one video query M1 needs.

- `DurationMS *int`, `PublishedAt *time.Time`: nullable columns as pointers
  (unknown until the worker probes the file / until the video is ready).
- `ListChannelVideos(channelID, limit)`:
  ```sql
  WHERE v.channel_id = $1 AND v.status = 'ready'
  ORDER BY v.published_at DESC, v.id
  LIMIT $2
  ```
  - Only `ready` videos are public; uploading, failed and removed never show.
  - `ORDER BY published_at DESC, v.id`: the `id` tie-breaker makes the order
    **deterministic** when two videos have the same timestamp. That matters
    for pagination later (M6): without a total order, a video could appear on
    two pages or none.
  - `LIMIT` caps the result (24 from the handler).
  - Index used: `videos_channel_created_idx (channel_id, created_at DESC)`
    narrows to the channel; with few videos per channel the sort is trivial.
    If channels grow large, an index on `(channel_id, published_at DESC)
    WHERE status = 'ready'` would match exactly. Noted for M9 measurement.

More video queries (create on upload, status changes) arrive in M2/M3.

## M5 changes

### `WatchVideo` and `VideoForWatch`
The watch page needs the video, its displayed size and its channel in one
go. `WatchVideo` **embeds** `Video` (Go struct embedding: its fields are
promoted, so `w.Title` works) and adds `Width`, `Height` (pointers because
they are NULL until the worker probes the file) and `Channel`.

`VideoForWatch` is one `JOIN` query (video + channel) rather than two
queries, reusing the shared `videoColumns`/`channelColumns` lists so the
column order matches the `Scan` everywhere.
- `pgx.ErrNoRows` → `ErrNotFound`, so the API layer never imports pgx.
- It returns the video **whatever its status**; the API decides who may
  see it. Keeping access rules in one place (the handler) avoids two
  different notions of "visible".
- A malformed id fails inside Postgres (`invalid input syntax for type
  uuid`); the handler maps that to 404 via `isInvalidUUID`.

What would break if removed: the watch endpoint would need two round trips,
or would duplicate column lists that drift from `Scan`.

## M6 changes
`ListChannelVideos` and its `scanVideo` helper were removed: channel pages
now use `ChannelVideos` in `feed.go`, which returns cards and pages with a
cursor.
