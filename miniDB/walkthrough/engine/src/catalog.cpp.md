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

## M7 changes: `DropTable` (line 303)
1. `ddl_mu_`: one DDL at a time (as CREATE).
2. In its own transaction: take **X on the table**. This waits until every transaction using the table
   has finished, and keeps new ones out until the commit.
3. Delete the table's rows from the three system tables (`delete_where`, a lambda reused three times).
   These are logged heap deletes, so a crash before the commit rolls them back and the table is still there.
4. Still before the commit, under the catalog's exclusive latch: set `dropped`, move the indexes and the
   table into the graveyards. "Unpublish before the commit releases the lock": the next transaction to get
   the table lock already sees the flag.

```mermaid
sequenceDiagram
    participant D as DropTable
    participant L as LockManager
    participant Q as running query on t
    Q->>L: holds S on t
    D->>L: X on t (waits)
    Q->>L: commit, releases S
    L-->>D: X granted
    D->>D: delete system-table rows, set dropped, move to graveyard
    D->>L: commit, release X
    Q->>Q: a later statement with an old pointer: RequireNotDropped throws
```

**Edge case.** If the commit itself fails (a disk error during fsync), the transaction is rolled back and
the system tables still list the table, but the in-memory catalog already says it is dropped. A restart
reloads the catalog from the system tables (the source of truth). CREATE INDEX has the same window (M5).
