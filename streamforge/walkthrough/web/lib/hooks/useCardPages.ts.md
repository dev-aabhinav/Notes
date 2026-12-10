# `web/lib/hooks/useCardPages.ts`

## What this file is for (plain English first)
The "Load more" machinery for listings: load the first page, and when the
viewer asks for more, hand back the bookmark slip (cursor) to get the next
page and add it below.

## Concepts introduced here
- **Accumulating pages**: state keeps an array of pages; the list shown is
  all their videos concatenated.
- **Functional state updates** (`setState((s) => ...)`): the update uses
  the latest state, even if several updates are queued.
- **Path guard on late answers**: a "load more" answer for an old path
  (the viewer moved to another channel) is ignored.

## Block by block
- The effect loads page 1 for `path`.
- `next` = the last page's `nextCursor`.
- `loadMore()`: sets `loadingMore`, fetches `path?cursor=...` (or
  `&cursor=` if the path already has a query), appends the page, or keeps
  the error (pages already shown stay visible).
- Returns `first` (the channel details on a channel page), `videos`,
  `loading`, `error`, `hasMore`, `loadingMore`, `loadMore`.

## What would break if removed
Only the first 24 videos would ever be reachable.
