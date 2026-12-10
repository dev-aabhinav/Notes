# `api/internal/views/flush.go`

## What this file is for (plain English first)
Every ten seconds the office **copies the whiteboard into the ledger and
wipes what it copied**. If the ledger is unavailable, the tallies are
written back on the whiteboard so nothing is lost.

```mermaid
flowchart TD
    T[tick every 10 s] --> S[SPOP up to 500 members from dirty]
    S --> M[MULTI: HGETALL + DEL each pending hash; EXEC]
    M --> A[store.ApplyViews: one Postgres transaction]
    A -- ok --> L[log 'views flushed']
    A -- error --> R[Restore: HINCRBY back + SADD]
    L --> N{got a full batch?}
    N -- yes --> S
    N -- no --> T
```

## Concepts introduced here
- **Batching writes**: thousands of heartbeats become one transaction of
  three statements every 10 s. Postgres sees `UPDATE videos ... views +
  37` once instead of 37 single-row updates fighting over one row lock.
- **Take-then-delete without losing increments**: `SPOP` removes members;
  then for each, `HGETALL` + `DEL` inside one MULTI/EXEC (all or nothing).
  If a heartbeat arrives between the SPOP and the EXEC, it increments the
  hash *and re-adds the member*: we take its increment now, and the next
  flush finds an empty hash and skips it. A heartbeat after the EXEC starts
  a fresh hash. So every increment is taken exactly once. (Walk through
  both orderings in an interview; this is the key correctness argument.)
- **Compensating action**: if the database write fails, `Restore` adds the
  counts back with `HINCRBY` and re-adds the members.
- **At-most-once on crash**: if the process dies *between* popping and
  committing, that batch is lost. Bounded (≤ 500 video-days, ≤ 10 s of
  counts), documented in ADR 0027. Exactly-once would need a "processing"
  list and recovery logic; not worth it for view counts.
- **Several flushers are safe**: SPOP hands each member to exactly one
  caller, so every API instance can run one. No leader election.
- **Type alias** `type Delta = store.ViewDelta`: the same type under a
  local name, so `*store.Store` satisfies `Sink` directly with no adapter.

## Block by block
- `Delta`, `empty`.
- `Pop(ctx, n)`: SPOP n; TxPipelined HGETALL+DEL per member; on a failed
  EXEC put the members back (nothing was deleted). `parseDelta` splits
  `day|video`, parses `v`, `w`, `r0..r19`, ignores anything odd.
- `Restore(ctx, ds)`: pipelined HINCRBYs and SADDs.
- `Sink` interface: `ApplyViews(ctx, []Delta) error`.
- `Flusher{Counter, Sink, Interval, BatchSize, Log}`:
  - `Run`: ticker; on cancel, one final flush with a fresh 5 s context.
  - `FlushAll`: batches until a batch is not full or something fails.
  - `flushBatch`: pop → apply → on error restore (with a fresh context,
    because the original one may be the cancelled one) → log.

## How main.go runs it
The flusher gets its **own** context, cancelled only after the HTTP server
has finished in-flight requests, then main waits for it. Order: stop
accepting requests → finish them (their heartbeats land in Redis) → final
flush → exit.

## What would break if removed
Views would stay in Redis forever: the watch page, trending and the
dashboard would show nothing.

## M8 changes
- `flushBatch` records every batch: size, duration, ok or error; if both
  the database write and the restore to Redis failed, the lost video-days
  are counted in `views_lost_video_days_total` (should stay 0; the
  at-most-once case of ADR 0027 made visible).
