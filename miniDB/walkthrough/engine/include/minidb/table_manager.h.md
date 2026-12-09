# Walkthrough: `engine/include/minidb/table_manager.h` (M5)

**Library analogy.** The desk clerk for one kind of request: "file this card" / "remove that card".
They put the book in its box AND update every index drawer that lists it, ask the reservation office
(lock manager) first, and if a drawer says "this title is already filed", they undo what they did and
tell you.

## Operations
| Call | Does |
|---|---|
| `Insert(txn, table, row)` | validate; IX table; X on each unique key value; heap insert; X row; one entry per index |
| `Delete(txn, table, rid)` | IX table; X row; read the row; X on its unique key values; remove index entries; heap tombstone; **return the row** |
| `Get` / `Scan` / `IndexScan` | S on the table (per isolation level), then read |

## Locks (ADR 0028)

| | READ UNCOMMITTED | READ COMMITTED | SERIALIZABLE |
|---|---|---|---|
| reads | none | S table, released after the statement | S table until commit |
| writes | IX table, X row, X unique keys | same | same |

## The two bugs this file's design came out of
1. **Unique key rollback anomaly.** T1 deletes id 5 (its index entry goes), T2 inserts id 5 (fits),
   T1 aborts: the old row returns but its index entry cannot -> two rows with id 5, one entry.
   Found by `ContendedUniqueInsertsAndDeletes` ("index by_id has 11 entries for 12 rows").
   Fix: X lock on the unique key VALUE (FNV-1a hash of its bytes) for inserts and deletes.
2. **ABA on RIDs.** A READ COMMITTED caller finds a RID, then deletes it; in between the row may be
   deleted by someone else, its slot reclaimed and reused by another row. `Delete` returns the row it
   really deleted, so the caller can check (the table crash test does).

```mermaid
sequenceDiagram
    participant T1
    participant T2
    participant K as lock "id=5"
    T1->>K: X (delete id 5)
    T2->>K: X (insert id 5): WAITS
    T1->>T1: abort: row and index entry back
    T1->>K: release
    K-->>T2: granted: tree says 5 exists -> DuplicateKeyError
```

## Edge cases
- A duplicate found while holding the key lock is certain (committed row or own transaction).
- The partial work of a failed insert is removed with forward operations; commit or abort both end clean.
- IndexScan collects RIDs first, then fetches rows: no heap latch while a leaf latch is held.

## M6
- `DeleteIf(txn, table, rid, still_matches)`: Delete only if the row, once X-locked and re-read, still
  satisfies the condition (DELETE / UPDATE ... WHERE under READ COMMITTED; the ABA case).
- `ScanEach` / `IndexScanEach`: streaming versions with a callback that can stop (LIMIT budgets).
