# `pkg/store/migrations/00005_channel_videos_index.sql`

## What this file is for (plain English first)
An index shaped exactly like the channel page's question: "this channel's
finished films, newest first, starting after this one".

## Concepts introduced here
- **Partial index** (`WHERE status = 'ready'`): only ready rows are in it,
  so it is smaller and every entry is a candidate.
- **Composite index order**: `(channel_id, published_at DESC, id DESC)`
  matches the WHERE (equality on channel, then the row comparison) and the
  ORDER BY, so Postgres walks it in order and stops after 25 entries. No
  sort step.
- Why the existing index was not enough: 00001's channel index is on
  `created_at`, which suits the studio but not the public page.

## Block by block
`CREATE INDEX videos_channel_ready_idx ON videos (channel_id, published_at
DESC, id DESC) WHERE status = 'ready';` and its `DROP` in Down.

(The home feed uses the global ready-videos index from 00001 on
`published_at`; with the id tie-break it still only reads a page worth.)

## What would break if removed
Nothing functionally. The channel page would scan and sort all of a
channel's videos for each page: fine at 10 videos, slow at 10,000.
