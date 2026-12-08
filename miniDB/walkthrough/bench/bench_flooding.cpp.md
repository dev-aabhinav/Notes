# Walkthrough: `bench/bench_flooding.cpp`

**Question:** does one full table scan flush the hot pages of a skewed point-lookup workload out of the
buffer pool, and does LRU-2 prevent it?

```
./build/bench_flooding [reps=3]
```

## Workload design (read the header comment with this)
- A 1M-key B+ tree (~5,700 pages), random insertion order.
- Pools of 512, 1,024 and 2,048 frames (9%, 18%, 36% of the tree), for **LRU** and **LRU-2**.
- Lookups are skewed at the **page** level: Zipf(0.99) picks one of ~5,700 leaf-sized key ranges, the
  range id is scrambled with `HashKey` (so hot ranges are spread over the file, not clustered at the
  start), then a uniform key inside the range. Skewing keys directly would not make *pages* hot in the
  same way.
- Phases: 300,000 untimed warm-up lookups; **A** 50,000 lookups (baseline); **B** one full scan with a
  lookup after every 200 scanned keys (~5,000 lookups competing with the scan); **C** 50,000 lookups
  after the scan, with the first 5,000 reported separately (how fast the pool recovers).
- `DropOsCache()` before each phase so a pool miss is a real device read.

## Metric: "disk %" instead of hit rate
Every lookup touches 4 pages (header, root, internal, leaf). The top 3 are almost always hits, so the
page hit rate looks great even when most lookups go to disk. **Disk % = lookups that needed at least one
pool miss** is what a user feels. Hit rate is printed in brackets for comparison.

The numbers are deterministic given the seeds; the program warns if disk % differed between reps.
Latencies are the median over reps.

## Result (project3, `bench/results/flooding_2026-11-22.md`, process run 1, shared VM)
| policy | pool | A baseline disk % | B during scan disk % | C first 5k after scan disk % |
|---|---|---|---|---|
| LRU | 2,048 (36%) | 13.2 | 21.8 | 19.0 |
| LRU-2 | 2,048 (36%) | 10.6 | 10.2 | 9.9 |
| LRU | 512 (9%) | 39.2 | 50.0 | 38.7 |
| LRU-2 | 512 (9%) | 31.7 | 31.1 | 30.5 |

Under LRU the scan raises disk % sharply; under LRU-2 it does not move. Also note LRU-2 is better even at
baseline (it keeps genuinely hot pages better), but its p50 latency was higher in that run (e.g. 2.00 us vs 0.59 us
at 512 frames). A plausible cause is the O(log n) set operations vs LRU's O(1) list; this was not
measured separately, so say "plausible" in an interview, not "because".
