# Walkthrough: `engine/src/transaction_manager.cpp` (M2)

## Begin (line 10)
Create the transaction, store it, append `BEGIN`. Not forced: if the process dies right after, nothing
of this transaction can be on disk without later records anyway.

## Commit (line 22)
```cpp
lsn_t lsn = log_->Append(COMMIT, txn);
log_->FlushUntil(lsn);           // THE commit point
txn->state = kCommitted;
active_.erase(txn->id);          // destroys *txn
```
- **Commit = "the COMMIT record is durable".** The data pages can stay dirty in memory for a long time
  (**no-force**): if the machine crashes, redo rebuilds them from the log.
- Remove the `FlushUntil` and commits return before they are durable. The power-loss crash test and five
  deterministic tests catch exactly this (verified by mutation testing, ADR 0020).
- Cost: one fsync per commit, typically the slowest step of a transaction. M3/M9 can add group commit.

## Abort (line 37)
```cpp
lsn_t next = txn->prev_lsn;
while (next != kInvalidLsn) {
    record = log_->ReadRecord(next);           // must exist: throw otherwise
    next = UndoRecord(*record, txn, bpm_, log_);
}
FinishRollback(txn);
```
Walks the chain newest -> oldest. `UndoRecord` (in `recovery_manager.cpp`) returns where to continue, so
it can jump over whole finished operations (`OP_END.undo_next`) and over compensations.
Runtime rollback and recovery's undo share this single function: one implementation to get right.

## FinishRollback (line 51)
Append `ABORT` (not forced: if it is lost, recovery sees an unfinished rollback and completes it, which
the CLRs make cheap), mark aborted, erase (destroys the object).

## ActiveTransactions (line 63) / Adopt (line 72)
`ActiveTransactions` feeds the checkpoint record. `Adopt` rebuilds a loser during recovery with its last
LSN and bumps `next_txn_id_` past it.

## Tests
`RecoveryTest.RuntimeAbortRestoresTreeExactly` (abort after 150 removes with merges and 200 inserts with
splits restores the exact tree), plus every crash test that includes aborts (20% of the random workload).

## M3 changes
Each method locks `mu_` only around the map / counter, never while calling the log manager, so the lock
order "log mutex -> transaction manager mutex" used by checkpoints (which call `ActiveTransactions` inside
the log's critical section) can never be reversed. `ActiveTransactions` skips transactions with
`end_logged` set.

## M4 changes
`locks_->ReleaseAll(txn)` in `Commit` (after `FlushUntil`) and in `FinishRollback` (after the ABORT record).
Releasing before the commit is durable would let others read data a crash could still take away
("early lock release": a known optimization that needs extra care).
## M7 changes
`commit` (line 39) is published after the COMMIT record is durable; `abort` (line 70) after the rollback
and ABORT record. So the dashboard never shows "commit" for a transaction a crash could still undo.

## M9 changes: transactions that only read leave no trace
- `Begin` no longer appends BEGIN (the log manager writes it before the first real record).
- `Commit` (line 25): if `prev_lsn` is invalid (nothing in the log), no COMMIT record and **no fsync**. Locks are
  released as always. **Why this is safe:** everything a reader saw was committed durably, because under strict 2PL a
  writer keeps its X locks until after its COMMIT fsync returns. (READ UNCOMMITTED may see uncommitted data: by
  definition, and unchanged by this.)
- `FinishRollback` (line 66): no ABORT record for a transaction with nothing to undo.
- `ActiveTransactions` (line 87): lists only transactions with records. A read-only transaction has nothing to undo,
  and if it writes later, its first record comes after the checkpoint record (both are appended under the log mutex,
  and the list is taken inside it), so recovery sees it by scanning from the checkpoint.

Measured: 20 SELECTs went from 20 fsyncs and 40 records to none; read throughput about 6.5x.
