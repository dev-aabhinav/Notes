# Walkthrough: `bench/cache_probe.cpp`

A program **with no timing inside**: it runs one workload on one structure R times, so an external tool
(cachegrind or perf) can count instructions and cache misses.

```
./build/cache_probe prepare
./build/cache_probe <map_random|map_asc|btree> <scan|range1000> <R>
```

**The subtraction trick:** run with R = 0 and R = 5 (or 20), subtract the counters, divide by
R x 1,000,000 keys. Everything that is the same in both runs (building the map, loading the tree,
warming the pool) cancels out, leaving the cost per key of the workload itself.

- `prepare` builds the B+ tree file once (the header page is page 0 of a new file, which the btree mode
  relies on: `BPlusTree tree(&bpm, 0)`).
- B+ tree mode warms up (full scan + one pass) and warns on stderr if the pool missed during the
  measured repetitions.
- Same keys and start positions as `bench_range_scan` (same seeds 42 and 7).

Driven by `cachegrind_cache_misses.sh` and `perf_cache_misses.sh`.
