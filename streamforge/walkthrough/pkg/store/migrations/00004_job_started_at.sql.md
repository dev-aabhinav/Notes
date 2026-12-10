# `pkg/store/migrations/00004_job_started_at.sql`

## What this file is for (plain English first)
Adds one column, `jobs.started_at`: when an editor picked up the to-do card
for the current attempt. With `created_at` (when the card was pinned on the
board) it tells the studio how long the video waited in the queue.

## Concepts introduced here
- **Database clock vs worker clock.** `started_at` is set with `now()` in
  the claim query, so both ends of "waited in queue" come from the same
  clock (Postgres). A worker whose clock is 3 s off cannot distort it.
- **Additive migration.** A nullable column with no default: instant on
  Postgres, and old code that does not know about it keeps working.

## Block by block
- `Up`: `ALTER TABLE jobs ADD COLUMN started_at timestamptz;`
- `Down`: drops it.
- The claim in `pkg/queue/postgres.go` overwrites it on every attempt, so
  after a retry it is the start of the latest attempt (the UI says
  "includes earlier attempts and retry waits").

## What would break if removed
The queue-wait stage would have no end time; the claim query would fail
because it sets a column that does not exist (and `CheckSchema` stops the
API and worker starting against a database that lacks it).
