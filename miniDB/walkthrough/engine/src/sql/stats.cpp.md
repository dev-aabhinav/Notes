# Walkthrough: `engine/src/sql/stats.cpp` (M6)

- `Analyze`: scans OUTSIDE the mutex (other tables' statistics stay available), decodes rows, tracks
  min/max/nulls and a `std::set` of distinct values per column, counts pages; then stores under the mutex.
- `Get`: fresh enough -> a copy with rows adjusted by the net change; else `Analyze`.
- `NoteChange`: `changed += |delta|`, `net += delta` (an earlier version let inserts and deletes cancel out).
