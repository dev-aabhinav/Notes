# `bench/sql/explain-claim.sql`

## What this file is for (plain English first)
Pins **10,000 job cards on the board in one go** (all with the same time
stamp, like a backfill), asks the records office how it would pick the
next one, then **takes them all down again** (the transaction is rolled
back). Before migration 00008 the plan read all 10,000 and sorted them;
after, it reads one.

## Concepts introduced here
- **Rolled-back experiments**: `BEGIN ... ROLLBACK` lets you insert test
  rows, `ANALYZE` and `EXPLAIN` without leaving anything behind (DDL and
  `ANALYZE` are transactional enough for this in Postgres).
- **Ties in an ORDER BY**: one statement = one `now()`, so the 10,000 jobs
  share `run_at`.

## Block by block
`BEGIN`; insert 10,000 noop jobs; `ANALYZE jobs`; `EXPLAIN (ANALYZE,
BUFFERS)` of the claim's inner SELECT including `FOR UPDATE SKIP LOCKED`;
`ROLLBACK`.

## What would break if removed
Nothing at run time; the before/after claim plans could not be reproduced.
