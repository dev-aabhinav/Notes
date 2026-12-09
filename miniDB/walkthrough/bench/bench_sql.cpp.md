# Walkthrough: `bench/bench_sql.cpp` (M6)

Checks the planner against reality: for `age BETWEEN 0 AND x` at 0.1% .. 100% of 100,000 rows, the plan
the planner picks, and the measured time of BOTH alternatives through the storage primitives the executors
use. Also a selective join with and without an index on the join column, and SQL overhead (point lookups,
single-row INSERTs). Its first run showed the planner wrong at 20% (index 17.7 ms vs full scan 10.6 ms);
the cost constant was refitted from that run's numbers (0.08 -> 0.17). Result: `sql_2026-12-09.md`.
Honest limit: the refit was checked on the same benchmark (in-sample).
