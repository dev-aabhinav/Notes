# Walkthrough: `engine/src/log_manager.cpp` (M2)

Read `log_manager.h.md` first.

## Helpers (anonymous namespace, line 13)
`WriteAll` / `ReadUpTo`: the same loop-until-done patterns as `DiskManager` (short writes and reads,
`EINTR` retry). `ReadUpTo` returns fewer bytes at end of file instead of failing, because "the log ends
here" is a normal answer during recovery.

## Constructor (line 52)
- `open(O_RDWR | O_CREAT, 0644)`, then `fstat` for the size.
- **New or headerless file** (size < 16): write the 16-byte header (`"MDBWAL01"`, version 1), `ftruncate`
  to exactly 16 bytes (a crash could have left a few garbage bytes), and **fsync** before anything else,
  so a log file never exists without a valid header.
- **Existing file:** check the magic bytes (refuse to treat some other file as a log), and assume the
  whole file is log until recovery says otherwise.
- `buffer_.reserve(kBufferSize)`: one allocation for the lifetime of the log manager; `clear()` later
  keeps the capacity.

## Destructor (line 94)
`FlushAll()` inside try/catch (destructors must not throw). Losing these records on an I/O error is
acceptable: any transaction that committed already forced its own records.

## Append (line 107)
```cpp
if (buffer_.size() + kMaxLogRecordSize > kBufferSize) WriteBuffer();
record.lsn = next_lsn_;
if (txn) { record.txn_id = txn->id; record.prev_lsn = txn->prev_lsn; txn->prev_lsn = record.lsn; }
SerializeLogRecord(record, &buffer_);
next_lsn_ += record.size;
... counters ...; if (append_observer_) append_observer_(*this, record);
```
- Make room *before* appending, so **a record never straddles** the buffer and the file. `ReadRecord`
  relies on that: a record is entirely in one place.
- The transaction chain is updated here, in one place, for every record type.

## WriteBuffer (line 135) and Sync (line 145)
`WriteBuffer`: one `pwrite` of the whole buffer at `written_end_`, advance `written_end_`, `clear()`.
`Sync`: `fsync` (unless disabled for benchmarks), then `durable_end_ = written_end_` and notify the
durable observer. The observer runs **after** fsync returns: the published value is never ahead of
reality, which the power-loss test depends on.

**M4 fix: the observer is now called BEFORE `durable_end_` is stored** (it used to be after).

```cpp
if (durable_observer_) durable_observer_(written_end_);   // 1. tell the test
durable_end_.store(written_end_);                          // 2. let other threads see it
```

Library analogy: the archivist photocopies the day's notes into the fireproof safe (fsync), then writes
"safe up to page 40" on the board. Other clerks read the board and go home happy. The inspector (the
test) keeps their own record. In the old order the board was updated first and the inspector second; a
clerk could read the board and leave, the building burned before the inspector wrote anything, and the
inspector later "lost" a page that was in fact in the safe.

What went wrong in code: thread A, inside `Sync` (holding the log mutex), stored `durable_end_`. Thread B,
whose COMMIT was already in that flushed buffer, called `FlushUntil`, took the **lock-free fast path**
(`lsn < durable_end_`), returned, and the workload counted B's transaction as finished. A kill landed
before A called the observer, so the test still had the old durable end, and its simulated power cut was
allowed to cut **below** B's COMMIT. Recovery correctly treated B as unfinished, and the test reported
"contents match neither N nor N+1". The engine was durable all along: only the test's knowledge of
durability lagged.

What breaks if the order is reversed again: `WalTest.ObserverHearsOfDurableBytesBeforeOtherThreads`
fails at once, and the 4-thread power-loss crash test fails rarely (about once in a few dozen runs).

## FlushUntil (line 159)
```cpp
if (lsn < durable_end_) return;
WriteBuffer();
Sync();
```
Why `lsn < durable_end_` is enough: the buffer is always written whole, so a record that *starts* before
the durable end also *ends* before it.

## ReadRecord (line 179)
1. Outside `[16, next_lsn)`: no record.
2. `lsn >= written_end_`: decode straight from the buffer.
3. Otherwise read the 40-byte header from the file, take its size (sanity-checked), read the whole record,
   decode, and check that the LSN stored inside equals `lsn`. That last check catches a caller asking for
   an offset that is not a record boundary but happens to look like one.

Cost: two `pread`s and a copy per record. Recovery scans with it, which is why analysis and redo each
cost about 2.5 ms per MB of log on the test VM (`bench/results/recovery_2026-12-08.md`). A sequential
scanner reading large chunks would be faster: a known optimization.

## TruncateTo (line 214)
Validate the offset, `ftruncate` the file, reset all three positions to `end`, `Sync()` (so the
shortened length is durable). After this, appends continue exactly where the valid log ended.

## Tests (`wal_test.cpp`)
`AppendAssignsGrowingLsnsAndChainsTransactions`, `ReadsFromBufferAndFromFile`,
`FlushUntilSyncsOnlyWhenNeeded`, `ReopenedLogKeepsRecords`, `TruncateCutsTheTailAndAppendingContinues`.

## M3 changes
- `Append` = lock, `AppendLocked`, unlock, **then** call the append observer. The crash tests' observer
  calls `FlushAll()`, which takes the same mutex; calling it under the lock would deadlock
  (`std::mutex` is not recursive).
- `AppendLocked` also sets `txn->end_logged` when it appends a COMMIT or ABORT.
- `FlushUntil` checks `lsn < durable_end_` once without the lock (cheap common case) and again with it
  (another thread may have flushed while we waited): the **double-checked** pattern, correct here because
  `durable_end_` is atomic.
- `AppendCheckpoint(fill)`: the checkpoint's list of running transactions is collected while the log mutex
  is held, so no other record can be appended between taking the list and placing the checkpoint. Why that
  matters: if a COMMIT slipped in between, the checkpoint would list a committed transaction as running;
  recovery reads only after the checkpoint, would never see that COMMIT, and would roll the committed
  transaction back. Found by reasoning about the race while making checkpoints concurrent (a test would
  rarely hit it).
## M5: fsync the log found at open

The constructor sets `durable_end_ = file size`: "everything here is durable". After a `kill -9`
that was not true: the dead process's last appends may have reached the OS but never been fsynced.
Recovery then acted on them (redo wrote data pages built from them), and a power loss afterwards could
remove the records while the pages kept their effects. Fix: `fsync` the file in the constructor before
claiming it. PostgreSQL fsyncs its data directory after a crash for the same reason.

Test: `RecoveryTest.LogFoundAtOpenIsMadeDurableBeforeRecoveryUsesIt` (child A leaves unsynced log
bytes, child B recovers with a tiny pool and dies at its first append, the parent cuts the log at the
reported durable end). Honest limit: the simulation cannot tell whether an fsync happened; it checks
that the claim is made before recovery acts. The fsync is what makes the claim true on a real disk.

## M7 changes
- Line 176: every append writes its LSN into the ring (under `mu_`, which the append already holds).
- Line 210: after a flush (write + fsync), publish `log_flush` with the durable end.
- `RecentLsns` (line 296): reads the ring starting at the oldest slot (`recent_next_`), skips empty slots
  (`kInvalidLsn`) and any LSN at or beyond `next_lsn_` (after `TruncateTo` cut a torn tail at startup).
