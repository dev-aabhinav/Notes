# `server/src/models/Post.ts`: posts

## What this file is for

The `Post` model: `author`, `text` (≤ 2,000), `imagePublicIds` (≤ 4), `likeCount`,
`commentCount`, `createdAt`. Plus the one index the feed depends on.

**Hostel analogy.** Notices pinned on the common-room board. The notice itself says how many
people signed "+1" (the counter); the actual signatures go in a separate book, because a popular
notice could collect thousands and the board pin can't hold that.

## Concepts first used here

### Counters (denormalisation)
Storing a value you *could* compute (`likeCount` = number of Like documents) so reads are cheap.
The cost: every write must keep it in step. It's the classic trade: faster reads, more careful writes.

### Why likes aren't an array on the post
Friends arrays are capped (1,000); likes on a post aren't. An unbounded array grows the document
towards the 16 MB limit and makes every feed read load all those ids just to show "42 likes"
(ADR 0026).

### Compound index and `SORT_MERGE`
`{ author: 1, createdAt: -1, _id: -1 }`: entries sorted by author, then newest first within each
author. The feed asks for 20 authors' posts newest first. MongoDB opens 20 small index ranges,
each already in order, and **merges** them like merging sorted lists in merge sort, stopping after
21 results. No "load 800 posts and sort them" step. I checked this with `explain` (see
`walkthrough/bench/feed-query-plan.mts.md`): `LIMIT > FETCH > SORT_MERGE > IXSCAN`, 21
documents examined.

*Remove the index and:* MongoDB scans the collection, sorts every match in memory (and refuses
once that sort needs over 100 MB of memory unless it spills to disk).

### `_id` in the index
`createdAt` can repeat (two posts in the same millisecond). `_id` is unique, so `(createdAt,
_id)` is a total order, which the cursor needs (see `lib/timeCursor.ts.md`).

### `min: 0` on counters
A validator that only runs on `.save()`; `$inc` updates skip it. It documents intent more than it
protects.

## Tests
See `test/m3-tests.md`.
