# `bench/feed-query-plan.mts`: proving the feed uses the index

## What this file is for
A script that fills a throwaway database with 2,000 synthetic posts by 50 authors, runs the feed
query for 20 of them with `.explain('executionStats')`, and prints the plan stages and how much
was read. Result saved in `bench/results/2026-12-16-feed-query-plan.md`.

## Concepts first used here

### `explain`
Asks MongoDB *how* it would run a query instead of running it for results. `executionStats` adds
real counts: index keys examined, documents examined, documents returned.

### Reading a plan (innermost stage first)
- `IXSCAN`: walk an index range.
- `SORT_MERGE`: merge several already-sorted streams (one per author).
- `FETCH`: load the documents the index entries point to.
- `LIMIT`: stop after 21.
- What's **absent** matters most: no `SORT` (in-memory sort) and no `COLLSCAN` (reading the whole
  collection).

### The result
21 documents examined, 21 returned, out of 800 matching. Ideal: work proportional to the page,
not to the data.

### What it does NOT claim
No timings. "The query is fast" would need a timed benchmark at realistic size; this proves only
the plan shape. Keep that distinction in interviews.

### `.mts`
TypeScript file forced to ES-module mode, so top-level `await` works outside the `server`
package.
