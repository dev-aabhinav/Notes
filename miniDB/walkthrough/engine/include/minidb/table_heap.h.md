# Walkthrough: `engine/include/minidb/table_heap.h` (M5)

**Library analogy.** A row of boxes on a shelf, each box pointing to the next. New books go into the
last box (or a new box at the end). A "removed" book gets a red sticker with the remover's name; the
book stays until the remover has signed out, because they might change their mind.

## Responsibilities
- `Insert(row bytes, txn) -> RID`: last page (the hint can lag; follow `next` to the real end, write
  latches left to right), reclaim finished tombstones if full, else append a page.
- `Delete(rid, txn)`: live -> tombstone of txn (without a transaction: free at once).
- `Get(rid)`, `Scan(fn)`, `ScanAll()`: live rows only; a scan copies one page's rows out under a read
  latch and calls `fn` with no latch held.
- `UndoOperation(op_end, txn, bpm, log)`: rollback of a finished heap operation, by RID.

## Logging pattern (same as the B+ tree)

```mermaid
sequenceDiagram
    participant H as TableHeap::Insert
    participant P as page (write latch)
    participant L as log
    H->>P: BeginWrite (snapshot)
    H->>P: insert row (maybe reclaim / compact / link a new page)
    H->>L: PAGE_WRITE for each changed page
    H->>L: OP_END(kHeapInsert, page, slot, undo_next = txn's LSN before)
    H->>P: release latches
```
A crash before OP_END: recovery undoes the page writes physically (nobody else could have touched the
latched pages). After OP_END: undo is logical - free that slot - whatever has happened to the page since.

## Why undo by RID
Another transaction may have inserted rows into the same page or compacted it. Restoring old bytes
would erase those rows. "Free slot 3 of page 12" is correct whatever the bytes look like now.

## Edge cases
- Rows larger than 4060 bytes throw `std::invalid_argument` before anything changes.
- If `NewPageWrite` throws (pool exhausted) after a reclaim changed the page, the snapshot is restored.
- Pages are never removed from the chain; space freed by deletes is reused only in the last page.

## What breaks if removed
- The finished check (reclaim only after the deleter ended): a rollback would "unmark" a slot that a
  new row now uses (test `TombstonesAreReclaimedOnlyAfterTheDeleterFinishes`, mutation caught).
- The OP_END: rollback would fall back to byte-level undo and erase other transactions' rows
  (`AbortUndoesByRidAroundOtherTransactionsChanges`).

## C++ notes
- `std::atomic<page_id_t> last_page_hint_`: read and written by many inserting threads without a lock;
  a stale value is harmless (the code walks forward).
- `std::function<bool(txn_id_t)>`: the heap does not depend on `TransactionManager`, it is handed a
  question to ask.
