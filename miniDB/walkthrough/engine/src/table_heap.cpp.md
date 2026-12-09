# Walkthrough: `engine/src/table_heap.cpp` (M5)

Read `table_heap.h.md` first.

- Constructor (new heap): `NewPageWrite`, `BeginWrite(txn)`, `Init` - logged like any page change, but
  no OP_END: creating an empty page is not undone (harmless; the catalog row pointing to it is).
- `Insert`:
  1. shared `CheckpointLatch` (no checkpoint mid-operation), remember `txn->prev_lsn` (`before`);
  2. write-latch the hinted last page and walk `next` to the real end (`page = FetchPageWrite(next)`:
     the new latch is taken before the old guard is released - crabbing);
  3. `BeginWrite`; try insert; if full and a finished check exists, reclaim tombstones and retry;
  4. else allocate a page, link it, insert there;
  5. `LogPending` on each page, then the OP_END - latches still held; on any exception restore the
     snapshots and rethrow.
- `Delete`: write latch, must be a heap page with a live slot, tombstone (or free without txn), log, OP_END.
- `Get`: read latch, live slots only. `Scan`: one page at a time, rows copied out, callback without latches.
- `UndoOperation`: write latch, `BeginWrite(txn)`, free the slot (undo insert) or clear the tombstone
  (undo delete), `LogPending`, then a CLR with `undo_next = op_end.undo_next` while still latched.
  Same crash-safety argument as the tree's compensations.

What breaks if removed: the walk along `next` (two threads appending pages from the same stale hint
would both link a page after the same last page, losing one of them).
