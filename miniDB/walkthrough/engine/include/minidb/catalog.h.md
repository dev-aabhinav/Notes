# Walkthrough: `engine/include/minidb/catalog.h` (M5)

**Library analogy.** The library's own register of which shelves exist and what each card form looks
like, kept *on a shelf of the library itself*, so the fire insurance (the WAL) covers it too. The first
box (page 0) says where that register starts.

## What is stored

```mermaid
flowchart TD
    P0["page 0: magic MDBCAT01 + first pages"] --> T["mdb_tables (id, name, first_page)"]
    P0 --> C["mdb_columns (table_id, position, name, type, length, nullable)"]
    P0 --> I["mdb_indexes (id, name, table_id, columns '0,2', is_unique, tree_header)"]
    T --> H["user table heap"]
    I --> B["index B+ tree"]
```
At open the rows are read into `TableInfo` / `IndexInfo` (sorted by id, so lists keep creation order).

## DDL
- `CreateTable`: validate name ("mdb_" reserved), uniqueness, max row size <= page; in one transaction
  create the heap and insert the catalog rows; commit; publish.
- `CreateIndex`: validate; in one transaction: **X lock on the table** (waits for every running user
  of it), build the tree from the current rows (UNIQUE duplicates -> abort, `DuplicateKeyError`),
  insert the catalog row, **publish before commit**.

Why publish before commit: writers take their table lock (IX) and only then read the index list. While
the build holds X, no writer can be past that point; the first writer after the commit sees the index.
Publishing after the commit would leave a window where a writer misses it.

## Bootstrap
A new database: page 0 and the three system heaps are created in one transaction. If a crash undid
that (page 0 zero), the next open bootstraps again. Page 0 with something else on it -> error.

## Edge cases
- One DDL at a time (`ddl_mu_`); lookups use a `shared_mutex` (`mu_`).
- A failed CREATE INDEX leaves nothing behind (transaction aborted; tested after reopen).
- No DROP in M5: pointers to `TableInfo` / `IndexInfo` stay valid for the catalog's life.

## C++ notes
- `std::vector<std::unique_ptr<TableInfo>>`: the vector may reallocate, but the objects it points to
  never move, so `TableInfo*` handed out stays valid.
- `std::shared_mutex` with `std::shared_lock` (readers) and `std::unique_lock` (DDL publish).
- A function template `InTransaction(db, body)`: begin, run, commit, or abort and rethrow on exception.

## M7 changes: DROP TABLE
- `TableInfo::dropped` (line 64): an `std::atomic<bool>`, set by `DropTable`.
- `DropTable(name)`: removes the table and its indexes, in its own transaction.
- `dropped_tables_`, `dropped_indexes_`: a "graveyard". Dropped objects are moved here instead of freed.

**Why never free them?** A statement on another thread may have looked the table up just before the drop
and still hold the `TableInfo*`. Freeing it would make that pointer dangle (use-after-free). Instead the
object stays alive, flagged, and `TableManager` refuses to use it (`RequireNotDropped`). The cost: a few
hundred bytes per dropped table until the server restarts. The table's *pages* are not reused either
(no free-space map yet), so the data file only grows; ADR 0032 notes this.
