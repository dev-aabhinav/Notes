# `pkg/store/migrations/00008_jobs_claim_index.sql`

## What this file is for (plain English first)
The job board's **index cards were sorted by pin time only**. An editor
asks "the oldest card, and among cards pinned at the same moment, the one
with the lowest number". When a whole batch is pinned at the same moment
(a backfill), the index cannot answer the second half, so the office
pulled **every** card of the batch and sorted them, for every single
pick-up. The new index is sorted by **pin time, then number**: exactly the
question, so the office reads one card.

```mermaid
flowchart LR
  subgraph Before["index (run_at)"]
    B1[read all 10,000 tied rows] --> B2[Incremental Sort by id] --> B3[take 1: 2.65 ms]
  end
  subgraph After["index (run_at, id)"]
    A1[read 1 row in index order] --> A2[take 1: 0.075 ms]
  end
```

## Concepts introduced here
- **The index must match the ORDER BY** (all columns, same direction) for
  `ORDER BY ... LIMIT 1` to stop after one row.
- **Ties**: `now()` is the transaction's start time, so rows inserted in one
  transaction get the same timestamp.
- **Partial index** `WHERE status = 'pending'`: only waiting jobs, so it
  stays small however many finished jobs pile up.
- **Prefix index is redundant**: `(run_at)` is a prefix of `(run_at, id)`;
  keeping both costs a write on every enqueue and status change for nothing.
- **Plain `CREATE INDEX` vs `CONCURRENTLY`**: plain locks writes while it
  builds (milliseconds at our size); `CONCURRENTLY` avoids that but cannot
  run inside goose's transaction.

## Block by block
- Header: the finding with numbers, the fix, why the old index goes.
- `+goose Up`: create `jobs_pending_run_at_id_idx`, drop `jobs_pending_run_at_idx`.
- `+goose Down`: the reverse.

## Tests
`TestClaimWithTiedBacklog` (pkg/queue): 500 tied jobs, claim must return the
smallest id, and the claim's plan must use this index with no Sort step. It
fails without the migration (checked).

## What would break if removed
Claims would still be correct, only slow with big tied backlogs, and
`TestClaimWithTiedBacklog` would fail.
