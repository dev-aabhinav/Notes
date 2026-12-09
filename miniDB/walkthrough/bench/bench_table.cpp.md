# Walkthrough: `bench/bench_table.cpp` (M5)

**Library analogy.** Timing two ways of finding every book from 1990-1995: walk every shelf, or use
the year index and fetch each book from wherever it is. For a few books the index wins by far; for
most of the library walking the shelves wins, because the index sends you back and forth.

What it measures (one thread, fsync off, 1,000 rows per transaction):
1. insert rate with 0, 1, 2 secondary indexes (the cost of keeping indexes);
2. `WHERE id = k`: index scan vs full scan;
3. `WHERE age BETWEEN 0 AND x` for ~0.1% .. 100% of rows: index scan vs full scan, with a 4 MB pool
   and with a 256 KB pool. The ratio column is what the M6 planner must predict (EXPLAIN).

Every result is checked (index result count == filtered scan count; prints WRONG otherwise).
Results: `bench/results/table_2026-12-09.md`.
