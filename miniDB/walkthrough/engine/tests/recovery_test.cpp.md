# Walkthrough: `engine/tests/recovery_test.cpp` (M2)

Ten deterministic crash scenarios. Fixture: a fresh database with an empty B+ tree (leaf and internal max 4,
so a few keys already cause splits and merges), created and closed cleanly so its header page is known.
`ExpectAfterRecovery(expected)` opens the database (recovery runs), asserts `CheckIntegrity() == ""` and
exact contents, and returns the `RecoveryStats`.

| Test | Crash point | Key assertions |
|---|---|---|
| `CommittedTransactionSurvivesCrashWithNoPagesFlushed` | after a commit, 4096-frame pool (nothing evicted) | data present; `redo_applied > 0` (pages existed only in the log) |
| `UncommittedChangesAreUndoneEvenIfTheyReachedDisk` | loser did 200 inserts + 100 removes in an 8-frame pool (its pages were evicted to disk), log flushed | committed keys only; `losers == 1`; `undo_logical == 300` |
| `RuntimeAbortRestoresTreeExactly` | no crash: abort after 150 removes (merges) and 200 inserts (splits) | tree identical to before, valid |
| `CrashInTheMiddleOfASplitIsUndonePhysically` | append observer kills at the 2nd PAGE_WRITE of one operation (only a split has 2+) | `undo_physical >= 2` |
| `CrashDuringRollbackIsCompleted` | rollback of 120 operations killed at its 25th CLR | `undo_logical == 95`: nothing undone twice |
| `CrashDuringRecoveryIsRecovered` | first crash leaves a 100-insert loser; the next open's recovery is killed at its 30th CLR | `undo_logical == 70` on the third open |
| `TornLogTailIsCutOff` | 11 junk bytes appended to the log after a crash | `torn_tail`; data intact; appending and reopening still work |
| `LoserThatSpansACheckpointIsFullyUndone` | loser inserts 50, checkpoint, inserts 50 more | `checkpoint_lsn != 0`; all 100 undone (older records reached via `prev_lsn`) |
| `InterleavedWinnerAndLoser` | two open transactions alternate inserts on disjoint keys; only one commits | only the winner's keys |
| `CleanShutdownNeedsNoRedo` | no crash | `redo_applied == 0`, `losers == 0` |

The exact counts (300, 95, 70) are the strongest assertions: they prove CLRs prevent double undo, and
that recovery resumes rather than restarts.

`armed` in the split test: the observer must ignore the splits of the earlier committed transaction; it is
switched on just before the loser starts. `page_writes_in_op` resets at every `OP_END`.

## M3 change
Two scenarios use 16 frames instead of 8 (crabbing needs more pins per operation).
## M5: two deterministic regression tests

- `LogFoundAtOpenIsMadeDurableBeforeRecoveryUsesIt`: child A (big pool: no evictions, so its records
  reach the file unsynced) leaves an uncommitted transaction; child B (16 frames) recovers and dies at
  its first append; the parent cuts the log at the durable end last reported and recovers: only the
  committed keys, valid tree. Shared memory (`mmap MAP_SHARED`) carries the reported durable end out
  of the children.
- `UnfinishedOperationsAreUndoneBeforeLogicalUndo`: builds the exact shape (leaves of 4, keys 0..170)
  in which undoing loser A's inserts borrows from the leaf that loser B was in the middle of changing.
  Thread B is parked inside the append observer while holding its leaf latch; thread A inserts 151,
  152; then the process dies. With the old single-pass undo: "key outside parent range". My first two
  attempts did NOT trigger the bug (a parent split separated the leaves; then no underflow): I printed
  recovery's undo lines to see why, and derived the shape that does.

## M9 changes
The test that cuts the log back to its durable end converts the LSN to a file offset (`FileOffsetOf`).
