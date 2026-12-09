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

## M7 changes

- `ReplaceAll` (line 70): replace every occurrence. The search continues *after* the inserted text
  (`pos + to.size()`), so a replacement that contains `from` cannot loop forever.
- `HidePrefix` (line 82): runs on every result, including errors, because error messages contain table
  names ("no table 'v_3fa94c1e_t'" must read "no table 't'"). Row values are left alone: they are data.
  **C++:** `for (std::string* text : {&r->error, &r->message, &r->plan})` loops over a braced list of
  pointers (an `std::initializer_list<std::string*>`), a short way to apply one action to three members.
- `InternalName` (line 89): refuses a name starting with `v_`, so a visitor cannot create
  `v_bbbb0002_x` and land inside someone else's namespace.
- `OwnTableCount` (line 96): counts catalog tables with the prefix. `n += bool` adds 1 for true.
- `ResolveTable` (line 103): see the header's flowchart. The `v_` check comes first, so even guessing
  another visitor's full internal name fails with the same "no table" message as a name that does not exist
  (no information leak through different errors).
- `RollbackOpenTransaction` (line 132): clears `txn_` *before* aborting, so if `Abort` throws, the session
  does not keep a pointer to a finished transaction.
- `Execute` (line 141): `StatementDeadline deadline(...)` is created after parsing (parsing is bounded by the
  16 KB body limit) and lives until `Run` returns or throws.
- DDL (line 213): CREATE TABLE checks `max_tables`; CREATE INDEX and DROP resolve the table *for write*,
  so visitors cannot index or drop shared tables. ANALYZE without a table name only analyzes tables the
  visitor can see (line 256).
- SELECT (line 311): the `ExecContext` gets a lambda `[this](name) { return ResolveTable(name, false); }`.
  The planner calls it for every table name (`Planner::LookupTable`), so the planner knows nothing about visitors.
- Line 329: stop pulling rows at `max_result_rows` and set `truncated`. The rest is never computed, so a
  huge SELECT costs only what was returned (plus any blocking operator such as a sort).
- INSERT (line 386): refuse if statistics' row count + new rows exceeds `max_rows_per_table`. The count comes
  from statistics, which every insert and delete updates, so it is exact for the visitor's own tables.

**Edge case.** UPDATE is a delete plus an insert per row: the count is unchanged, so the row limit never
blocks an UPDATE.
