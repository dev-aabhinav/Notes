# Walkthrough: `engine/src/catalog.cpp` (M5)

Read `catalog.h.md` first.

- `HeaderPage`: `PageHeader | magic[8] | three first-page ids`.
- The three system schemas are function-local `static const Schema` (built once, on first use).
- `InTransaction(db, body)`: begin; run; on exception abort and rethrow; else commit. Used by all DDL.
- Constructor: empty data file -> `Bootstrap(false)`; page 0 with the magic -> `Load()`; page 0 all
  zeros (a crashed bootstrap was undone) -> `Bootstrap(true)`; anything else -> error.
- `Bootstrap`: page 0 latched, `BeginWrite`, three heaps created, magic and first pages written,
  `LogPending`, commit. Runs in the Database constructor before other threads exist.
- `Load`: columns grouped by table id and placed at their positions; tables and indexes sorted by id;
  index column list `"0,2"` parsed back into positions; trees opened from their header pages.
- `CreateTable` / `CreateIndex`: see the header walkthrough. `CreateIndex` builds with
  `heap->Scan(...)`, stopping at the first duplicate in a UNIQUE index.

**C++ feature: function template with a generic callable** (`template <typename F> void InTransaction(Database*, F body)`):
any lambda can be passed; the compiler generates one version per lambda type.

Edge case: `IsUserName` reserves `mdb_` so users cannot create a table that collides with the system tables.
