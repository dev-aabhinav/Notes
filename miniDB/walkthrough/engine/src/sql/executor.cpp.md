# Walkthrough: `engine/src/sql/executor.cpp` (M6)

- `Open`/`Next` wrappers time each call (`steady_clock`) and count rows; `Explain` indents children.
- Scans: `ScanEach` / `IndexScanEach` with a callback that applies the filter and returns false once the
  budget is reached.
- NestedLoopJoin: reads the inner once into a vector; for each outer row tries each inner row.
- IndexNestedLoopJoin: evaluates the outer key; NULL -> no lookup; else `IndexScanEach({key},{key})`.
- Sort: decorates each row with its evaluated keys, `std::stable_sort`, undecorates.
- Count: pulls everything, returns one row. Limit: returns false after N without asking the child.

## M7 changes
`CheckDeadline()` is called in six places:
- `Executor::Next` (line 54): once per row any operator returns (the non-virtual wrapper, so every
  operator gets it for free);
- the two scans' buffering loops (lines 99, 131), which may read many rows before returning one;
- **inside** the nested-loop join's inner loop (line 199, "a big cross product can take long inside ONE
  Next()"): a join that matches nothing would otherwise never return from a single `Next()` call;
- the index nested-loop join's per-match callback (line 251);
- Sort's key-building loop (line 286).
DML loops in `session.cpp` (lines 392, 428, 480) check it too.
