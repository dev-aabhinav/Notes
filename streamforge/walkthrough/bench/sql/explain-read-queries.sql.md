# `bench/sql/explain-read-queries.sql`

## What this file is for (plain English first)
Asks the **records office to explain how it would fetch** each of the busy
lists (feed, a later feed page, related videos old and new, Trending) and
then actually do it, timing every step: `EXPLAIN (ANALYZE, BUFFERS)`. It is
how M9 saw that Trending added up 35,000 rows per call and the old related
query read every video to return 12.

## Concepts introduced here
- **`EXPLAIN ANALYZE`**: runs the query and shows the plan with real row
  counts and times per step. Compare "rows" with what the query returns:
  reading 5,000 rows to return 12 is the smell.
- **`BUFFERS`**: how many 8 KiB pages each step touched; a measure of work
  that does not depend on a warm or cold cache.
- **psql variables**: `\gset` stores a query's result in variables
  (`:'vid'`), so the script picks a real video and cursor itself.
- Plan words: Seq Scan (read the whole table), Index Scan, Incremental Sort,
  top-N heapsort, Hash Join, Nested Loop, Memoize, Append (UNION ALL).

## Block by block
Header (how to run, load-test database only); feed first page; a cursor
100 videos down and the next page; pick the newest fixture video and its
channel; related with the M8 query; related with the M9 query; Trending.

## What would break if removed
Nothing at run time; the evidence in `raw-2026-12-19-m9-explain.log` could
not be reproduced.
