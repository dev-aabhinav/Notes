# `pkg/store/migrations/00007_observability.sql`

## What this file is for (plain English first)
Three small changes to the studio's records for M8:
1. A box on every **job card for the job sheet's reference number**
   (`jobs.trace_context`), so the editor can continue the same sheet.
2. A **sign-in sheet for editors** (`workers`): each editor writes "I'm
   here, N of my M desks are busy" every few seconds. An idle editor holds
   no card, so the job board alone cannot tell you they exist.
3. An **index on finish time**, so "how many films were finished each
   minute of the last hour" does not read every card ever written.

```mermaid
erDiagram
    jobs { bigint id PK
        jsonb trace_context "NEW, default {}"
        timestamptz finished_at "NEW index (partial)" }
    workers { text id PK "WORKER_ID, host-pid"
        text version
        int slots "CHECK > 0"
        int busy "CHECK >= 0"
        timestamptz started_at
        timestamptz last_seen_at }
```

## Concepts introduced here
- **jsonb column with a default**: `NOT NULL DEFAULT '{}'`. Adding a
  column with a constant default is instant in Postgres 11+ (no table
  rewrite), and every old job gets `{}` = "no trace, start a new one".
- **Heartbeat / presence table**: liveness is "seen recently", not a flag
  someone must clear; a crashed process simply stops refreshing.
- **Partial index** `WHERE finished_at IS NOT NULL`: pending and running
  jobs (no finish time) are left out, so the index is smaller.
- **CHECK constraints** repeat the rules the code follows.

## Block by block
- The header comment explains each change and points at ADR 0028.
- `+goose Up`: `ALTER TABLE jobs ADD COLUMN trace_context`, `CREATE TABLE
  workers`, `CREATE INDEX jobs_finished_at_idx`.
- `+goose Down`: undoes them in reverse order.

## Tests
`store.CheckSchema` makes the API and worker refuse to start until this is
applied; `system_test.go` and `pkg/queue/trace_test.go` use the new parts.

## What would break if removed
The claim query (which reads `trace_context`) and every presence and
system-page query would fail.
