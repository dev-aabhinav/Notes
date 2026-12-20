# `bench/cmd/loadseed/main.go`

## What this file is for (plain English first)
The rehearsal theatre needs a **full catalogue of cardboard films** so the
lobby looks like a real cinema's: 200 cardboard directors with channels,
5,000 films released over the last month, each with a reel listed and a
week of ticket sales. This program writes them straight into the records,
in a few big SQL statements (about 0.8 s), with no real footage. It
**refuses to run** unless the records it is pointed at are named
"loadtest", so it can never fill the real studio's books with cardboard.

## Concepts introduced here
- **Set-based inserts**: `INSERT ... SELECT ... FROM generate_series(1, n)`
  makes n rows in one statement instead of n round trips.
- **`LATERAL` and when Postgres runs a subquery once**: a subquery that
  does not mention the outer row is *uncorrelated*, and Postgres may
  evaluate it once for all rows. The first version put
  `now() - random() * interval '30 days'` in such a subquery, so 5,000
  videos got the **same** publish time. `random()` in the select list runs
  per row; that is the fix.
- **Data shape changes query plans**: with all publish times equal, the
  feed's index could not order by id, so every page read all 5,000 rows.
  Benchmarks on wrongly shaped data measure the wrong thing.
- **`ANALYZE`**: refresh the planner's statistics so it knows the new sizes.

## Block by block
- Header comment: what is seeded, and that fixture users cannot log in
  (`password_hash` is `!fixture-cannot-log-in`, which no argon2 hash
  matches).
- Flags `-channels` (200), `-videos` (5000).
- `mustBeLoadTestDB` first, then `store.Open`.
- `steps`: users, channels (`lt_fixture_NNNN`, `[load test] channel NNNN`),
  videos (ready, 20 s to 10 min, random views, publish time per row, channel
  picked round-robin), renditions (one 720p row), `views_daily` (7 days).
- Each step prints its row count.
- **Shape check**: count distinct publish times; fail if fewer than 90% of
  the videos have their own.
- `ANALYZE`, then the total time.
- `mustBeLoadTestDB(dsn)`: parses the URL and checks the *database name*
  (the path), not the host.

## Tests
`main_test.go` covers the guard. The seeding itself runs in every
`loadtest.sh up`.

## What would break if removed
`loadtest.sh up` and every API read number (they need a catalogue).
