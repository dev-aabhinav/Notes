# Walkthrough: `engine/src/sql/planner.cpp` (M6)

Read `planner.h.md` first.

- `Analyze(cond)`: recognises `col op constant` (flipping `5 < col` to `col > 5`), `col BETWEEN c AND d`,
  `col IS [NOT] NULL`; a NULL constant -> "never true".
- `Selectivity`: as in the header; `RangeFraction` interpolates within [min, max].
- `Candidates`: the full scan, then per index: equalities on leading columns (exact: removed from the
  filter), then the tightest low/high bound on the next column (integer strict bounds adjusted; upper-only
  ranges start at the smallest non-NULL value), whether it delivers the ORDER BY (columns j.. after j
  equalities), cost from the fetched rows.
- `PlanSelect`: scope -> bind -> one table (cheapest including sort cost / LIMIT scaling) or join (conditions
  pushed to each table, both orders x {NL, INL}, join size from 1/max(distinct)) -> Sort -> Count / Project ->
  Limit (budget for the bottom scan when nothing blocks).
- `PlanTableAccess`: the cheapest access for DELETE / UPDATE.
**C++ notes:** a lambda captured by reference (`raise_lo`, `lower_hi`) mutates the enclosing locals; a
local `struct JoinChoice` with default member initialisers keeps the best plan found so far.

## M7 changes
`LookupTable` first asks `ctx_->resolve_table` if it is set (one line). Everything else is unchanged.
