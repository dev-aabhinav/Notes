# Walkthrough: `bench/bench_lookup.cpp`

**Question:** how fast are point lookups in the extendible hash table vs `std::unordered_map`, with
`std::map` and the B+ tree for context; warm and cold; hits and misses?

```
./build/bench_lookup [N=1000000] [runs=5] [bucket_size=255]
```

## Method
- Stored keys: the **even** numbers `0, 2, ..., 2(N-1)` in random insertion order. Hits = random even
  keys; **misses = random odd keys**, which fall *between* stored keys (so ordered structures do real
  work for a miss, instead of always falling off the same edge).
- Two `unordered_map` baselines: libstdc++'s default `std::hash<int64_t>` (identity) and `MixHash`
  (the same splitmix64 the extendible table uses). **The fair baseline is the mixing one**: same hash
  cost, so the difference is the data structure and the buffer pool.
- Warm: one untimed warm-up pass, pool sized to hold every page; records pool misses during timed runs
  (expected 0).
- Cold: a fresh pool per run with 10,000 lookups; with and without dropping the OS cache. Opening the
  structure (reading the meta/header page) is **inside** the timed region, as part of a cold lookup's cost.
- `Measure(label, queries, runs, fn)` returns the median; checksums must match (`all_match`), and the
  program exits with status 1 on a mismatch.

**C++ feature: lambdas** (`[&] { return LookupMap(umap_std, hits); }`): an inline anonymous function;
`[&]` captures surrounding variables by reference.

## Result (project3, `bench/results/lookup_2026-11-22.md`, 1M keys, shared VM)
| | warm hit, per lookup |
|---|---|
| unordered_map, identity hash | 26.1 ns |
| unordered_map, mixing hash (baseline) | 59.1 ns |
| extendible hash | 324.1 ns (0 pool misses) |
| B+ tree | 509.0 ns |
| std::map | 1,338.3 ns |

So the hash index is ~5.5x slower than the fair baseline. The project3 analysis traced it to buffer-pool
overhead (page-table hash lookup, pin, replacer bookkeeping, unpin) on 2 page accesses per lookup.
