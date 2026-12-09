# Walkthrough: `bench/bench_pool_contention.cpp` (M3)

**Question:** is the buffer pool itself the reason the tree does not scale?

```
./build/bench_pool_contention [seconds=1] [reps=3]
```
Two micro-workloads with no tree at all, 1/2/4 threads, 1,000 pages all in memory:
- **fetch+unpin, random page:** only the pool's mutex (taken twice per access).
- **read latch, same page:** `FetchPageRead(0)` from every thread: pool mutex plus one shared latch that
  every reader updates, like the tree's header and root pages.

## Result (`bench/results/concurrency_2026-12-09.md`)
| workload | 1 thread | 2 threads | 4 threads |
|---|---|---|---|
| fetch+unpin | 22,576,510 /s | 2,253,246 (0.10x) | 1,988,044 (0.09x) |
| read latch, same page | 17,090,259 | 4,789,774 (0.28x) | 5,184,657 (0.30x) |

So: the mutex alone loses 90% of throughput as soon as a second thread competes. A shared latch is
cheaper but not free: even "shared" mode writes a counter in the lock, and that cache line has to move
between cores on every acquire (cache-line ping-pong).

## What fixes it (ADR 0021)
Postgres: buffer mapping table split into partitions with shared locks for lookups, atomic pin counts,
and CLOCK replacement with atomic usage counts, so a hit takes no exclusive lock. B-link trees reduce the
latches on hot inner pages. Both are open options for a follow-up.
