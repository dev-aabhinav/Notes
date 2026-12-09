# Walkthrough: `engine/tests/txn_logging_test.cpp` (M9)

Read-only transactions and log truncation. The fixture's `Setup` creates table `t` (100 rows, UNIQUE index) and a
second table `r` for open readers: a SERIALIZABLE reader keeps its S lock on what it read until it ends, so a reader
of `t` would block a writer of `t` on the same thread forever (the first version of these tests hung exactly like that).

| Test | What it proves |
|---|---|
| `ReadOnlyTransactionsLeaveNoTraceInTheLog` | 50 SELECTs, a COUNT, BEGIN/SELECT/COMMIT, BEGIN/SELECT/ROLLBACK and a failing SELECT change no log counter (records, fsyncs, next LSN); one INSERT adds BEGIN + changes + COMMIT and exactly one fsync |
| `AWritingTransactionStillStartsWithBegin` | after reads then an UPDATE, the record at the pre-write position is the transaction's BEGIN; its chain from COMMIT back ends at BEGIN |
| `CheckpointsListOnlyTransactionsThatWrote` | an open reader is not listed; an open writer is |
| `RecoveryIgnoresOpenReadOnlyTransactions` | crash with a reader and a writer open: one loser, the writer's DELETE rolled back, 100 rows |
| `AQuietCheckpointTruncatesTheLog` | 300 inserts make >100 KB of log; a checkpoint leaves <200 bytes, the checkpoint as first record, LSNs larger than before; appends continue; everything is there after reopening |
| `ABusyCheckpointKeepsTheLog` | with a writer open (and a reader, which does not matter) nothing is truncated; after its ROLLBACK the next checkpoint truncates |
| `ACrashDuringTruncationLosesNothing` | kill at step 1 (new file written) and step 2 (renamed): the leftover `.tmp` is removed when the log is opened, all 100 rows are there, writes work |
| `VersionOneLogsAreStillRead` | a hand-made version 1 log: its record is read at LSN 16, and appending continues with LSN = offset |
| `TransactionIdsAreNotReusedAfterTruncation` | after truncations, and after deleting the master record (full scan), new ids are larger than every id used |

Mutation checks (each change put back temporarily, the named test failed): COMMIT for read-only transactions,
listing read-only transactions at checkpoints, the `.tmp` removal, the next-id rule in recovery's scan.
