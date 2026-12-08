# Walkthrough: `bench/bench_range_scan.cpp`

**Question it answers:** how fast are range scans on the B+ tree (through the buffer pool) compared with
`std::map`, when the pool is warm, when it is cold, and when even the OS cache is cold?

```
./build/bench_range_scan [N=1000000] [runs=5]
```

## Method
1. Keys `0..N-1` inserted in a **seeded random order** into: `std::map` (random order), `std::map`
   (ascending order: same contents, different memory layout), and the B+ tree (64 MB pool, then
   flushed to `bench_range.db`).
2. Four workloads with the **same start keys** for every structure: range 10 x 10,000 queries,
   1,000 x 1,000, 100,000 x 10, and one full scan.
3. Timed region: only the scan loop (`lower_bound`/`Begin`, walk `range` entries, sum the values).
   Building and generating keys are not timed.
4. Each cell = **median of `runs`** timed runs, with spread.
5. Conditions for the tree:
   - **warm**: full scan + one untimed pass first; asserts 0 pool misses during timed runs;
   - **cold pool, OS cached**: a fresh empty pool every run (reads come from the OS page cache);
   - **cold pool + OS dropped**: `DropOsCache()` before every run, and `ResidentFraction` records how
     much of the file was still cached (proof it was really cold).
6. All checksums must match across structures, or the row prints `CHECKSUM MISMATCH`.

The header prints the compiler and whether `NDEBUG` is set, so a result file shows it came from a
Release build.

## Result (project3, `bench/results/range_scan_2026-11-18.md`, one run, shared 4-vCPU VM, 1M keys)
| range x queries | std::map (random-insert) | B+ tree warm | warm speed-up | B+ cold pool, OS cached | B+ cold, OS cache dropped |
|---|---|---|---|---|---|
| 10 x 10,000 | 1.41 us | 0.45 us | 3.12x | 1.15 us | 15.68 us |
| 1,000 x 1,000 | 133.72 us | 3.34 us | 40.02x | 9.31 us | 144.98 us |
| 100,000 x 10 | 13,633.93 us | 351.57 us | 38.78x | 830.91 us | 12,829.42 us |
| full scan x 1 | 144,970.90 us | 5,962.78 us | 24.31x | 10,142.35 us | 153,714.86 us |

(per query, median of 5 runs). Why the warm tree wins: a leaf holds 255 keys contiguously (one
cache-friendly array walk), while `std::map` chases a pointer per node scattered over the heap (see
`map_node_gaps`). With the OS cache dropped, the tree pays real device reads and is about as slow as, or
slower than, the in-memory map. Spreads of up to +-64% on a shared VM mean only the large ratios are
robust; the honest summary is "about 3x on short ranges, 24-40x on long ranges, warm".
