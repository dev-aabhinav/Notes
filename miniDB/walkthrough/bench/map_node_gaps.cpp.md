# Walkthrough: `bench/map_node_gaps.cpp`

**Question:** why does a `std::map` built in random order scan slower than one built in ascending order,
even though they hold the same keys?

It builds both maps (1M entries, both alive at once, as in `bench_range_scan`) and, during an in-order
walk, measures the **address distance between consecutive nodes**:
- median and 90th percentile of |gap|,
- share of gaps exactly +64 bytes (the next node is the next heap chunk),
- share within 4 KB (same OS page).

Explanation it supports: each node is a separate `malloc` (a red-black tree node: pair + 32-byte
header, rounded to a 64-byte chunk). Inserted in ascending order, consecutive keys were allocated
consecutively, so an in-order walk moves forward through memory and the hardware prefetcher keeps up.
Inserted randomly, consecutive keys live far apart: every step is a likely cache miss.

`reinterpret_cast<std::intptr_t>(ptr)` converts a pointer to an integer so addresses can be subtracted.
No engine code involved (not linked to `minidb_engine`).
