# Walkthrough: `bench/hash_growth.cpp`

**Question:** how does the extendible hash table grow under uniform vs skewed (Zipfian) insert streams,
and what does a directory doubling cost?

```
./build/hash_growth [attempts=2000000] [universe=10000000] [pool_frames=65536] [uniform_only=0]
```

## Method
- Streams: uniform, Zipf theta 0.99, Zipf theta 1.2, each drawing `attempts` keys from a universe of
  10M. Skewed streams repeat popular keys, so many inserts are rejected duplicates (`dup rate` column).
- Pool of 65,536 frames (256 MB) so the whole table stays in memory: the benchmark measures the data
  structure, not the disk. It prints "pool misses after creation" to prove it (expected 0).
- Every insert is timed individually (`steady_clock`, microseconds). Inserts that triggered a doubling
  (detected by `NumDoublings()` changing) are reported separately with the depth reached; all other
  inserts give p50 / p99 / p99.9 / max.
- 10 checkpoints print the shape: distinct keys, depth, directory size, buckets, average fill, splits,
  doublings. At the end, buckets per local depth.
- `std::optional<ZipfGenerator> zipf;` + `zipf.emplace(...)`: **C++ feature: constructing an optional's
  value in place later**. Used because the generator's O(universe) setup should only happen for Zipf streams.

## Result (project3, `bench/results/hash_growth_2026-11-22.md`, uniform stream, 2M attempts, shared VM)
- Inserts without doubling: p50 0.29 us, p99 0.63 us, p99.9 3.96 us, max 3,545 us.
- Doubling cost grows with directory size: 3.2 us at depth 1 (2 entries), 10.2 us at depth 13
  (8,192 entries), 13.9 us at depth 14 (16,384 entries).

The rare multi-millisecond max is not explained by doubling (doublings took at most ~14 us); on a
shared VM a likely cause is the process being descheduled (not verified). One reason to report p99/p99.9 and not only the mean.
