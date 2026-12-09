# Walkthrough: `engine/src/database.cpp` (M2)

## Master record (lines 33 and 56)
Layout: `"MDBMSTR1"` (8) | checkpoint LSN (8) | CRC-32 of the first 16 bytes (4) | pad (4).

**ReadMasterRecord:** missing file, short read, wrong magic or bad CRC all return `kInvalidLsn`, meaning
"no usable checkpoint: scan the whole log". Never an error, because that fallback is always correct.

**WriteMasterRecord: the atomic-replace recipe**
1. Write `<path>.tmp` and `fsync` it (the new contents are durable under a temporary name).
2. `rename(tmp, path)`: POSIX guarantees rename is atomic. Any observer, including the system after a
   crash, sees either the old file or the new file, never a mix.
3. `fsync` the **directory**: a rename is a change to the directory's contents; without this, a power loss
   could forget the rename even though the file data was synced.

Why not overwrite in place? A crash halfway through an in-place write could leave a half-old, half-new
master record. Here the CRC would catch it, but then we would lose the checkpoint pointer; the rename
recipe never loses it.

## Constructor (line 87)
```cpp
disk_ = make_unique<DiskManager>(prefix + ".db");
log_  = make_unique<LogManager>(prefix + ".wal");   // + fsync option + observers
bpm_  = make_unique<BufferPoolManager>(frames, disk_.get(), policy, log_.get());
txns_ = make_unique<TransactionManager>(log_.get(), bpm_.get());
recovery_ = RecoveryManager(...).Recover(ReadMasterRecord(prefix + ".master"));
Checkpoint();
```
Every open runs recovery, even after a clean shutdown (then it finds nothing to do: test
`CleanShutdownNeedsNoRedo`). The checkpoint at the end means a crash soon after opening does not repeat
this recovery's work.

## Destructor (line 106)
A checkpoint (in try/catch). Then members are destroyed in reverse order (see `database.h.md`). If the
process is killed instead, none of this runs, which is the point of crash testing.

## Checkpoint (line 116)
```cpp
log_->FlushAll();            // 1. WAL rule for everything about to be written
bpm_->FlushAllPages();       // 2. all dirty pages to the data file
disk_->Sync();               //    ... and fsync it
append CHECKPOINT{active txns, next txn id}; FlushUntil(it);   // 3.
WriteMasterRecord(prefix_ + ".master", lsn);                   // 4. publish
```
Order is everything:
- Step 2 before step 3: the checkpoint record claims "no change before me is needed for redo". That is only
  true once the pages **and the data file's fsync** are done.
- Step 3 before step 4: the master record must never point at a checkpoint record that is not durable.
- Running transactions are listed because their older records are still needed for undo.

## Interview angle
"How do you update a small metadata file atomically?" Write a temp file, fsync it, rename over the old
one, fsync the directory.

## M3 changes to Checkpoint
1. `std::unique_lock<std::shared_mutex> quiesce(bpm_->CheckpointLatch());`: waits until no index write
   operation is running and keeps new ones out (they hold the latch shared). Readers are not blocked.
2. The checkpoint record is appended with `log_->AppendCheckpoint(...)`, which collects the running
   transactions inside the log's critical section (see `log_manager.cpp.md`, M3).
**C++ feature: `std::unique_lock`**: RAII exclusive ownership of a mutex (like `lock_guard`, but movable and
able to unlock early).

## M4 changes to the constructor
Recovery runs with a temporary `TransactionManager` **without** a lock manager (single-threaded, no locks
needed; losers are undone directly). Afterwards the real lock manager (with its detector thread) and the real
transaction manager are created, continuing from the transaction id recovery reached.
## M5
After recovery and the transaction manager: `catalog_ = std::make_unique<minidb::Catalog>(this)`
(bootstrap or load), then the usual checkpoint. A brand-new database therefore always has page 0 = header.

## M7 changes
- Lines 109-112: the event log is connected **after recovery**. Recovery can touch thousands of pages; its
  summary is reported separately (`LastRecovery()`), and the live stream starts clean.
- Line 160: every checkpoint publishes `checkpoint` with its LSN.

## M9 changes: truncation at quiet checkpoints (line 173)
The checkpoint's fill function also notes whether the list of running transactions is empty (`quiet`). After the
master record points at the new checkpoint, a quiet checkpoint calls `RestartAt`. Everything that makes this safe is
already true at that moment:
- the checkpoint latch is held exclusively: no page change and no new data record can happen;
- every page has been flushed and the data file fsynced: nothing before the checkpoint is needed for redo;
- no transaction with records is running: nothing is needed for undo;
- the master record (already durable) names the checkpoint, which becomes the new log's first record.
The Database constructor and destructor checkpoint, so **every open and close truncates** when nothing is running.
