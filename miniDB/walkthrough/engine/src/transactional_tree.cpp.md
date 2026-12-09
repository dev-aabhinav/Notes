# Walkthrough: `engine/src/transactional_tree.cpp` (M4)

## LockForWrite (line 5)
IX on the tree, then X on the key: coarse to fine, the hierarchical locking rule. Taking them in the
other order would let a scan's S on the tree be granted while we already change a key inside it.

## Get (line 13)
`switch` on isolation:
- READ UNCOMMITTED: `tree_->Find(key)` directly. Can return a value written by an uncommitted transaction
  (`DirtyReadHappensUnderReadUncommitted`).
- READ COMMITTED: IS + S (waits for any writer holding X on the key, i.e. until it commits or aborts),
  read, then release the S lock, **unless** this transaction holds the key for writing (then the lock in
  its map is X, not S, and must stay).
- SERIALIZABLE: IS + S, kept until the end: a second read returns the same value
  (`RepeatableReadUnderSerializable`).

## Insert / Remove / Put (lines 40, 46, 52)
`LockForWrite`, then the tree operation with `txn` (so it is logged and undoable).

## Scan (line 59)
S on the whole tree (except READ UNCOMMITTED), collect `[lo, hi)`, release under READ COMMITTED.
The coarse S lock is why there are no phantoms (`PhantomPreventedUnderSerializableScan`) and also why a
long scan blocks every writer of that tree: the trade-off against key-range locking (ADR 0024).
