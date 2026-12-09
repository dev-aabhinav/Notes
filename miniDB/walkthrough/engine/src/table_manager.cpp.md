# Walkthrough: `engine/src/table_manager.cpp` (M5)

Read `table_manager.h.md` first.

- `HashKey`: FNV-1a 64-bit (start at the offset basis, for each byte XOR then multiply by the FNV
  prime). Simple, well-known, good enough to NAME locks: a collision only makes two writers wait for
  each other needlessly; it can never let a conflict through.
- `LockForRead`: no lock under READ UNCOMMITTED; else S on the table; returns "release after this
  statement" only for READ COMMITTED when this statement is what gave the lock.
- `UnlockAfterRead`: releases only a plain S (if the transaction also wrote, its lock is stronger and stays).
- `LockUniqueKeys`: for each UNIQUE index without NULLs in the key: `ResourceId::Key(tree header,
  HashKey(encoded key with zero suffix))`, X.
- `Insert`: validate -> IX -> index list -> unique key locks -> heap insert -> X row -> each index;
  on a unique conflict, remove this statement's index entries and tombstone its row, then throw.
- `Delete`: IX, X row, read the row (nullopt if gone), unique key locks, remove each index entry
  (checking the removed value IS this RID: otherwise the index is corrupt and we stop loudly), heap
  delete, return the row.
- `IndexScan`: S per isolation, iterate `[LowerBound(lo), UpperBound(hi)]` collecting RIDs, then fetch rows.

Mutations caught by the tests (M5): no wait on unique conflicts, readers without a table lock, delete
leaving index entries, failed insert leaving partial work, no unique key lock on insert, and on delete.

## M6
- `IndexScanEach` reads RIDs in batches of 64 while holding a leaf latch, releases the iterator, fetches
  the rows and calls the callback with no latch held; the next batch starts at `NextKey(last)` (+1 as a
  big-endian number). A mutation resuming AT the last key duplicated rows and was caught.
- `Scan` / `IndexScan` are now thin wrappers that collect into a vector.

## M7 changes
`RequireNotDropped` (line 21) is checked in `LockForRead`, `Insert` and `DeleteIf`, always **after** the
table lock is held. That order is what makes it airtight: `DropTable` sets the flag while holding X on the
table, so anyone who gets the table lock afterwards sees the flag (the lock manager's mutex orders the
two). Checking before taking the lock would leave a gap: check, then the drop happens, then the write.
