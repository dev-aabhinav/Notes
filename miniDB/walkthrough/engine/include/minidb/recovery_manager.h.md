# Walkthrough: `engine/include/minidb/recovery_manager.h` (M2)

## What it is for

**Analogy.** After a fire, the head librarian reopens the library in three passes over the register:
1. **Analysis:** read from the last "all boxes were shelved" note (checkpoint) to the last legible line.
   Note which jobs never finished. Tear off a half-written last line.
2. **Redo:** replay every change, finished jobs or not, onto the boxes, skipping boxes whose lid sticker
   says they already have it. The library is now exactly as it was the instant the fire started.
3. **Undo:** erase the unfinished jobs, latest change first, writing "erased" notes as you go, so that if
   another fire starts mid-way, the next librarian does not erase anything twice.

```mermaid
flowchart LR
    M[master record] --> A[ANALYSIS: find log end, losers]
    A --> R[REDO: repeat history, page_lsn decides]
    R --> U[UNDO: losers newest-first, CLRs]
    U --> C[checkpoint, open for business]
```

## Declarations

```cpp
lsn_t UndoRecord(const LogRecord& record, Transaction* txn, BufferPoolManager* bpm, LogManager* log);
```
Undo one record, return the next LSN to undo for that transaction. Shared by runtime `Abort` and
recovery. The four cases are documented in the comment and in `recovery_manager.cpp.md`.

```cpp
struct RecoveryStats { checkpoint_lsn, log_end, torn_tail, log_bytes_scanned, records_scanned,
                       redo_applied, redo_skipped, losers, undo_physical, undo_logical,
                       analysis_ms, redo_ms, undo_ms, total_ms, lines; };
```
Everything recovery did, with timings per phase. Tests assert on the counts (e.g. "exactly 70 logical
undos left after a crash during recovery"); the crash test and benchmarks use the timings; the dashboard
(M8) will stream `lines`.

```cpp
class RecoveryManager {
public:
    RecoveryManager(DiskManager*, LogManager*, BufferPoolManager*, TransactionManager*);
    RecoveryStats Recover(lsn_t checkpoint_lsn);
};
```
Created once by `Database`'s constructor, used once, discarded.

## The simplification (be ready to say it)
Full ARIES uses **fuzzy** checkpoints: it records which pages were dirty (with the LSN that first dirtied
them, `recLSN`) instead of flushing them, and redo starts at the smallest `recLSN`. miniDB's checkpoints
are **sharp** (everything flushed first), so redo can start at the checkpoint and there is no dirty page
table. Same correctness, a pause at each checkpoint instead (ADR 0019).
