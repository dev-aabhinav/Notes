# `api/internal/system/system.go`

## What this file is for (plain English first)
The **lobby board** of the studio: "films waiting for an editor, editors
at their desks, films finished in the last hour". Visitors look at it all
the time, so instead of phoning the records office for every glance, the
board is **rewritten at most every 5 seconds** and everyone reads the same
copy.

```mermaid
sequenceDiagram
    participant T1 as Tab 1
    participant T2 as Tab 2
    participant S as Snapshots (mutex)
    participant DB as Postgres
    T1->>S: Get
    S->>DB: QueueStats + Throughput
    DB-->>S: numbers
    S-->>T1: snapshot (TakenAt = now)
    T2->>S: Get (2 s later)
    S-->>T2: same snapshot, no queries
```

## Concepts introduced here
- **Small interface for what you read** (`Source`): the store satisfies it,
  tests pass a fake that counts reads.
- **Read-through cache with a TTL**: serve the last value if younger than
  `MaxAge`, else refresh. Database load becomes "one set of queries per
  5 s per API instance", whatever the number of viewers.
- **Mutex held during refresh**: concurrent callers wait for the one
  refresh instead of all querying at once (no **thundering herd** /
  cache stampede).
- **Injectable clock** (`Now func() time.Time`): tests move time without
  sleeping.
- **Errors are not cached**: a failed refresh returns an error, and the
  next call tries again. It never serves old numbers as if current.

## Block by block
- Package comment: two audiences (Prometheus via `QueueCollector`, the
  public page via `Snapshots`), and the lobby-board picture.
- `Source` interface: `QueueStats`, `Throughput`.
- `Snapshot{Queue, Throughput, TakenAt}`.
- `Snapshots{Source, MaxAge, Now; mu, last}`.
- `Get(ctx)`: lock; if `last` is fresh return a copy; else read both,
  store, return.

## Tests
`system_test.go`: `TestSnapshotsAreCachedForMaxAge`.

## What would break if removed
`GET /api/system` would have no data source; without the cache, every open
system page would query Postgres every 5 s.
