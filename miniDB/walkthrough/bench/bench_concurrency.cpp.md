# Walkthrough: `bench/bench_concurrency.cpp` (M3)

**Question:** how does B+ tree throughput change with 1, 2 and 4 threads, and how much does optimistic
latching help?

```
./build/bench_concurrency [seconds=2] [reps=3] [keys=200000]
```
- 200,000 even keys preloaded; 32,768-frame pool (everything in memory); no log manager. So it measures
  latching and the buffer pool mutex, not disk or logging.
- Workloads: read-heavy (95% Find), mixed (50/25/25), write-heavy (10% Find, 45% Insert, 45% Remove);
  inserts use odd keys so they usually succeed.
- Each thread runs until a shared `std::atomic<bool> stop` is set (`memory_order_relaxed`: only the flag
  itself matters, no other data is published through it, so the cheapest ordering is enough).
- Latency: 1 in 8 operations timed with `steady_clock` (timing every one would add overhead);
  p50/p99 via `std::nth_element` (O(n) selection, no full sort).
- Median of `reps` runs; the tree must pass `CheckIntegrity()` after every run or the program exits 1.

## Result (`bench/results/concurrency_2026-12-09.md`, shared 4-vCPU VM)
| workload (optimistic) | 1 thread | 2 threads | 4 threads |
|---|---|---|---|
| read-heavy | 1,892,764 ops/s | 357,995 | 412,254 |
| mixed | 1,620,583 | 233,046 | 318,369 |
| write-heavy | 1,759,924 | 237,280 | 262,682 |

At 4 threads, optimistic vs pessimistic: 1.9x, 3.8x, 2.4x faster; 0.6-2.9% of optimistic writes retried.
Single-thread numbers vary between runs on this VM (read-heavy was 2.37M in an earlier run).

## Why the curve goes DOWN with threads
Every tree operation takes the buffer pool's single mutex about 8 times (fetch + unpin for header, root,
internal, leaf). Contended, a `std::mutex` makes threads sleep in the kernel and wake up again (futex),
microseconds each instead of nanoseconds. `bench_pool_contention` isolates exactly that (next file).
p99 latency jumping from ~1 us to ~40-70 us is the signature of those sleeps.
