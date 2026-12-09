# Walkthrough: `engine/include/minidb/sql/stats.h` (M6)

**Library analogy.** The librarian's notebook: "users shelf: about 100,000 cards in 1,247 boxes; ages run
from 0 to 999, 1,000 different ages; 3% have no city". Rough numbers, but enough to decide whether to use
the age index or walk the shelves.

- `TableStats`: rows, pages, per column `ColumnStats{min, max, distinct, nulls}`.
- `Analyze(table)`: one full scan without locks (approximate by design; estimates never change results).
- `Get(table)`: cached stats, re-collected when missing or when more than 20% of the rows (at least 100)
  changed since; the row count is adjusted by the net change in between.
- `NoteChange(table, delta)`: sessions report inserted (+) / deleted (-) rows; `changed` counts both
  directions in absolute terms (100 inserts + 100 deletes = 200 changes: the values may differ now).

In memory only: the first query after a restart pays one scan per table it touches.
