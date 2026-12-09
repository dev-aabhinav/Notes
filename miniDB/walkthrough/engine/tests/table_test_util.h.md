# Walkthrough: `engine/tests/table_test_util.h` (M5)

- `CheckTableConsistency(db, table)`: for every index, the set of (key, value) in the tree must EQUAL
  the set {(codec.Encode(row, rid), rid)} over the heap's live rows, and the tree must pass
  `CheckIntegrity`. Catches missing entries, stale entries, wrong RIDs, duplicates.
- `RowSet(table)`: rows printed as `1|'ann'|NULL|` in a multiset (RIDs differ between runs).
Used by the catalog tests and the table crash loop.
