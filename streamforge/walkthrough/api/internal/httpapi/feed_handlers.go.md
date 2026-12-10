# `api/internal/httpapi/feed_handlers.go`

## What this file is for (plain English first)
The public listings desk of the box office: "what's on" (home feed), "what
has this director made" (channel page), and "if you liked this, try these"
(related, next to the player). Anyone may ask; only finished films are
listed.

## Concepts introduced here
- **API response types separate from store types** (`videoCard` vs
  `store.Card`): the JSON is a public contract (docs/API.md). The store can
  change without silently changing what browsers receive.
- **Absolute media URLs**: `posterUrl` points at the CDN
  (`MEDIA_BASE_URL/videos/<id>/thumbs/poster.jpg`), never at the API. The
  API never serves bytes of video or images.
- **Same 404 for hidden and missing** (from M5): `related` for a video that
  is not ready answers exactly like a missing one.

## Block by block
- `feedPageSize = 24`: divides evenly into 1, 2, 3, 4 and 6 columns, so the
  grid never has a ragged last row on a full page. `relatedCount = 12`.
- `videoCard`, `cardPage{Videos, NextCursor}`.
- `cards()`: converts store cards and adds the poster URL and channel.
  The poster always exists for a ready video (thumbnails are part of the
  pipeline), so no check is needed.
- `posterURL()`: reuses `store.VideoPrefix` so the path rules live in one
  place.
- `handleFeed`: decode cursor (400 on garbage) → `LatestVideos(limit+1)` →
  `nextCursor` → JSON. The comment notes "trending" waits for M7's views.
- `channelResponse` / `handleGetChannel`: moved here from
  `channel_handlers.go` in M6 because it is now a paged list. Handles are
  lower-cased (`/c/Alice` works). Cursor is decoded *before* the channel
  lookup, so a bad cursor is a 400 even for an unknown channel.
- `handleRelated`: loads the video with `VideoForWatch`; not found,
  invalid UUID, or not ready → 404. Then `RelatedVideos(id, channel, 12)`.

## Tests (`feed_handlers_test.go`)
See `feed_handlers_test.go.md`.

## What would break if removed
The home page, channel pages and related column would have no data. If
the `status = ready` filtering were lost (in the store), unfinished or
removed videos would appear publicly.
