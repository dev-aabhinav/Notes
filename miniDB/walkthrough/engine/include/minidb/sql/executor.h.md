# Walkthrough: `engine/include/minidb/sql/executor.h` (M6)

**Library analogy.** An assembly line of clerks: the one at the end asks the one before for "the next
card", who asks the one before, down to the clerk at the shelf. A clerk who must sort waits until they
have all cards; a clerk who needs only 10 stops asking after 10.

## The iterator (Volcano) model
`Open()` starts, `Next(row)` returns one row or false. Wrappers time each node and count its rows, so
`Explain(analyze)` prints estimates and actuals for the same tree.

| Executor | Blocking? | Notes |
|---|---|---|
| SeqScan | fetches in Open | filter inside; row budget for LIMIT; exposes the RID (DML) |
| IndexScan | fetches in Open | range [lo, hi] on index prefixes; filter; budget |
| Filter | no | |
| NestedLoopJoin | inner read once | combined rows always in query order (FROM table first) |
| IndexNestedLoopJoin | no | per outer row: index lookup on the inner join column (NULL keys skipped) |
| Sort | yes | stable; keys evaluated once per row; NULL first asc / last desc |
| Limit | no | never asks for row N+1 |
| Count | yes | one row |
| Project | no | computes the SELECT list |

```
Limit 5  (est. rows=5 cost=0.1; actual rows=5 time=0.020 ms)
  -> Project id  (...)
    -> IndexScan t_id on t  (full index, in order)  stop after 5  (...)
```

## C++ notes
- Abstract base class with pure virtual `DoOpen`/`DoNext`/`Describe` and public non-virtual `Open`/`Next`
  that add timing (the "non-virtual interface" idiom).
- `std::vector<std::unique_ptr<Executor>> children_`: the tree owns its children.
- `dynamic_cast` in the planner to find the scan at the bottom and give it a budget.

## M7 changes
`ExecContext::resolve_table`, a `std::function<TableInfo*(const std::string&)>`: how the planner turns a
table name into a table. Unset means "the catalog's names as they are" (M6 behaviour). A visitor's session
sets it to its `ResolveTable`, so namespaces live entirely in the session and the planner stays unaware.
