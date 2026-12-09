# Walkthrough: `engine/include/minidb/sql/planner.h` (M6)

**Library analogy.** Before fetching books, the head librarian estimates: "walking the whole shelf takes
1,247 box-openings; using the age index costs a hop to a random box per matching card; for ages 0-50 that
is 5,000 hops, cheaper; for ages 0-600, 60,000 hops, much dearer: walk the shelf".

## Cost model (ADR 0029)
- full scan = pages + 0.01 x rows
- index range scan = 3 + 0.18 x fetched rows (0.17 random fetch + 0.01 CPU)
- the constant was fitted on `bench_sql`; a first fit (0.08) from the M5 benchmark was wrong, and the
  benchmark caught the planner choosing the index at 20% of rows where a full scan was 1.7x faster.

## Selectivity
`col = c` -> 1/distinct; integer ranges -> fraction of [min, max]; other -> 1/3; AND multiplies; OR =
a + b - ab; NOT = 1 - s.

## Choices
```mermaid
flowchart TD
    Q["SELECT"] --> T{"one table or join?"}
    T -->|one| C["candidates: full scan + each index usable by equalities on leading columns + one range"]
    C --> O["add sort cost unless the index gives ORDER BY; scale by LIMIT if no sort"]
    O --> P["cheapest -> scan node (+ Sort) (+ budget)"]
    T -->|join| J["for outer in {A, B}: nested loop (inner read once) or index nested loop on an equality join column"]
    J --> P2["cheapest -> join node (+ Sort)"]
```
Then COUNT or the projection, then LIMIT (a row budget for the scan when nothing blocks in between).

## Key subtleties (found by the differential test)
- An index range with only an upper bound must start at the smallest NON-NULL value: NULLs sort first in
  the index and `col < x` is never true for them.
- Strict `<` / `>` on integers become inclusive bounds (+-1); on strings the bound stays inclusive and the
  condition stays in the filter.
