# `pkg/store/feed_test.go`

## What this file is for (plain English first)
Proves the programme office prints correct listings: page after page with
nothing missing and nothing printed twice, channel pages that only show
that channel's finished films, a sidebar that prefers the same director,
and a production sheet that only the director can edit.

## Concepts introduced here
- **Property-style check on paging**: walk every page with the real cursor
  and compare the union with the full expected list. That catches both
  gaps and repeats in one assertion.
- **Forcing ties**: several videos get the *same* `published_at`, so the
  test would fail if the id tie-breaker were missing.

## Block by block
- Helpers (`addVideo`, `channelOf`, `newUser`) create users, channels and
  videos with controlled statuses and publish times directly in SQL.
- `TestLatestVideosPagesWithoutGapsOrRepeats`: five ready videos, three of
  them (v3, v4, v5) with the *same* publish time, plus a processing and a
  removed one. It walks the feed **two cards at a time**, following
  `Cursor{last.PublishedAt, last.ID}`, fails on any repeat, checks all five
  were seen, and that the tied three come before v2 and v1 (newest first).
  Hidden statuses never appear.
- `TestChannelAndRelatedVideos`: a channel page only lists its own ready
  videos; related excludes the video itself and lists same-channel videos
  before others.
- `TestStudioPipelineAndEditing`: `MyVideos` includes unfinished videos and
  the job summary; `PipelineOf` returns upload and job pieces; editing
  works for the owner, returns `ErrNotFound` for another user and for a
  removed video.

## What would break if removed
Paging bugs are invisible with small demo data and appear only once a
channel has more than 24 videos. This file is where they get caught.

## M9 changes
`TestChannelAndRelatedVideos` adds a limit-1 case: with the two-part
query, the limit must apply to the whole list and the same-channel video
must still come first (`["a2"]`).
