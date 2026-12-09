# Walkthrough: `engine/src/sql/executor.cpp` (M6)

- `Open`/`Next` wrappers time each call (`steady_clock`) and count rows; `Explain` indents children.
- Scans: `ScanEach` / `IndexScanEach` with a callback that applies the filter and returns false once the
  budget is reached.
- NestedLoopJoin: reads the inner once into a vector; for each outer row tries each inner row.
- IndexNestedLoopJoin: evaluates the outer key; NULL -> no lookup; else `IndexScanEach({key},{key})`.
- Sort: decorates each row with its evaluated keys, `std::stable_sort`, undecorates.
- Count: pulls everything, returns one row. Limit: returns false after N without asking the child.
