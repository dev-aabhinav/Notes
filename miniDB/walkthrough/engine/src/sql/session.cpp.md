# Walkthrough: `engine/src/sql/session.cpp` (M6)

- `Execute`: parse (SqlError -> result with position), `Run`, time it.
- `Run`: transaction control, DDL (refused inside a transaction), ANALYZE, else `RunInTransaction`.
- `RunInTransaction`: autocommit or the open transaction; on QueryError / DuplicateKeyError /
  invalid_argument / TransactionAbortedError: abort the transaction, clear it if explicit, add "; the
  transaction was rolled back".
- `RunSelect`: plan; EXPLAIN returns the plan only; EXPLAIN ANALYZE runs and returns the plan with actuals.
- `RunInsert` / `RunDelete` / `RunUpdate`: see the header; UPDATE validates assignments (column exists, not
  twice, type matches) before touching any row.
**C++ feature: function template `Is<T>(stmt)`** wraps `std::holds_alternative` for readability.
