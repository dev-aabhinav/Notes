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
