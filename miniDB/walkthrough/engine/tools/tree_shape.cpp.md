# Walkthrough: `engine/tools/tree_shape.cpp`

A small command-line tool: builds a B+ tree with N keys (default 1,000,000) in **ascending** and in
**random** order and prints the shape. No timing.

```
./build/tree_shape [N]
ascending  keys=... height=... leaves=... internal=... avg_leaf_fill=... keys/leaf=... file_MB=...
random     ...
```

## Line by line
- `static void Report(...)`: `static` at file scope = visible only in this file (like an anonymous namespace).
- `BufferPoolManager bpm(16384, &dm);`: 16,384 frames x 4 KB = **64 MB**, larger than the whole tree,
  so no eviction affects the build.
- The inner `{ ... }` block destroys the pool (flush) and disk manager before `std::remove` deletes the file.
- `file_MB = (leaves + internal + 1 header) * 4096 / 2^20`.
- `std::shuffle(keys..., std::mt19937_64(2026))`: seeded, so "random" is the same every run.
- `std::atoll(argv[1])`: parses N; no validation (a tool, not a public interface).

## What it shows
- Ascending inserts leave leaves ~50% full (twice as many leaves, bigger file); random inserts ~69-74%.
- Height is 3 for 1M keys in both orders (the fan-out of 340 absorbs the difference).

Measured shapes are recorded in the project3 notes; for miniDB, run it and save the output under
`bench/results/` before quoting any number.
