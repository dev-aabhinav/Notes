# Walkthrough: `engine/src/recovery_manager.cpp` (M2)

Read first: `log_record.h.md`, `recovery_manager.h.md`, ADR 0017. Full sequence diagram:
`miniDB/docs/ARCHITECTURE.md` section 4.6.

## Helpers (line 15)
`MsSince` (milliseconds since a `steady_clock` time point) and `AddLine` (append to the human-readable
log, capped at 200 lines so a huge recovery cannot build a huge vector).

## UndoRecord (line 36): one undo step

### Case `kPageWrite` (line 38): physical undo of an unfinished operation
```cpp
bpm->GetDiskManager()->EnsurePage(record.page_id);
Page* page = bpm->FetchPage(record.page_id);
std::memcpy(page->GetData() + record.offset, record.before.data(), record.before.size());
LogRecord clr; clr.type = kClrPage; clr.page_id = ...; clr.offset = ...; clr.after = record.before;
clr.undo_next = record.prev_lsn;
lsn_t lsn = log->Append(clr, txn);
SetPageLsn(page->GetData(), lsn);
bpm->UnpinPage(record.page_id, true);
return record.prev_lsn;
```
- Only reached for page writes **not covered by an OP_END** (the operation was cut short), because
  OP_END's `undo_next` jumps over finished operations' page writes.
- `EnsurePage`: the page may have been allocated just before the crash and never written, so it can lie
  beyond the end of the data file.
- Raw `FetchPage`/`UnpinPage` instead of a `PageGuard` with `BeginWrite`: a guard would log a
  `PAGE_WRITE`, which is *undoable*. Undo steps must be logged as redo-only `CLR_PAGE`s instead.
- **Why physical undo is safe here:** operations run one at a time, so nothing else touched these bytes
  after the interrupted operation. M3 must preserve this (ADR 0017).

### Case `kOpEnd` (line 62): logical undo of a finished operation
```cpp
txn->compensating = true;
try {
    BPlusTree tree(bpm, record.tree_header_page);
    if (record.op == OpKind::kInsert) tree.Remove(record.key, txn);
    else                              tree.Insert(record.key, record.value, txn);
} catch (...) { txn->compensating = false; throw; }
txn->compensating = false;
LogRecord clr; clr.type = kClr; clr.undo_next = record.undo_next; log->Append(clr, txn);
return record.undo_next;
```
- The key may now live on a different page than when it was inserted (later splits and merges moved it),
  so undo by **meaning**: remove that key.
- The inverse operation's page changes are logged as ordinary `PAGE_WRITE`s. If a crash hits in the middle
  of it, recovery first undoes those writes physically (they have no CLR yet), then meets this `OP_END`
  again and repeats the logical undo. Correct either way.
- `compensating = true` stops the tree from writing an `OP_END` for the inverse operation (see
  `transaction.h.md`). The try/catch resets the flag even if the operation throws (no RAII guard for a
  bool here; a small `struct` with a destructor would be the RAII way).
- The `CLR` after it is the "done" marker: `undo_next` = the record before the original operation.

### Cases `kClr` / `kClrPage` (line 89), `kBegin`, others
Compensations are never undone: return their `undo_next`. `kBegin` returns `kInvalidLsn` (this
transaction is fully undone). Anything else (e.g. COMMIT would never be in a loser) just follows `prev_lsn`.

## Recover (line 103)

### 1. Analysis (line 108)
```cpp
std::map<txn_id_t, lsn_t> active;   // txn -> last LSN
if (checkpoint_lsn valid and the record there is a CHECKPOINT) { start there, seed `active` and max txn id }
else if (checkpoint_lsn given but invalid) { note it, scan from the start of the log }
loop: record = ReadRecord(lsn); if (!record) break;      // end of log or first damaged record
      if (txn record) active[txn] = lsn, track max id;
      if (COMMIT or ABORT) active.erase(txn);
      lsn += record->size;
log_end = lsn; if (log_end < NextLsn()) { torn tail: TruncateTo(log_end) }
```
- The first record that fails to decode **is** the end of the log. Everything after it is cut off, so new
  records will follow valid ones.
- A bad master record never causes data loss: scanning from the start of the log is always correct
  (just slower), because the head of the log is never deleted.

### 2. Redo (line 174)
For every `PAGE_WRITE` and `CLR_PAGE` from the scan start to `log_end`:
```cpp
disk_->EnsurePage(pid); Page* page = bpm_->FetchPage(pid);
if (GetPageLsn(page) < record->lsn) { memcpy after-image; SetPageLsn(lsn); Unpin(dirty) ; ++applied }
else { Unpin(clean); ++skipped }
```
- **Repeat history:** losers' changes are redone too. Then the database is in exactly the state of the
  moment of the crash, and undo can use the same code as a runtime rollback. (Skipping losers during redo
  would leave pages in states that the undo records do not describe.)
- `page_lsn < lsn` makes redo idempotent: a page that reached disk after the change is skipped; running
  redo twice (crash during recovery) changes nothing.
- Redo does not log anything: it only re-establishes logged state.

### 3. Undo (line 208)
```cpp
txns_->SetNextTxnId(max_txn_id + 1);
std::priority_queue<std::pair<lsn_t, Transaction*>> todo;   // max-heap
for each loser: todo.push({last_lsn, Adopt(id, last_lsn)});
while (!todo.empty()) {
    auto [next, txn] = todo.top(); todo.pop();
    if (next == kInvalidLsn) { txn_id_t id = txn->id; FinishRollback(txn); log line; continue; }
    record = ReadRecord(next); count physical / logical;
    todo.push({UndoRecord(*record, txn, bpm_, log_), txn});
}
log_->FlushAll();
```
- **C++ feature: `std::priority_queue`**: a heap; `top()` is always the largest element. With
  `pair<lsn, txn>`, the largest LSN, i.e. the **newest record across all losers**, is undone first. This
  global order guarantees an unfinished operation (always the newest records) is undone physically before
  any logical undo touches the same pages.
- `kInvalidLsn` is 0, the smallest possible key, so "finished" entries come out last.
- **Bug found by ASan during M2:** the first version read `txn->id` *after* `FinishRollback(txn)` had
  destroyed the transaction (heap-use-after-free). Release builds passed by luck. The fix copies the id
  first; the comment in the code says why.
- Final `FlushAll`: the CLRs and ABORTs must be durable before new work starts, otherwise a crash right
  after opening would redo the undo work.

## Tests
`recovery_test.cpp` (10 deterministic scenarios), `crash_recovery_test.cpp` and `tools/crash_test.cpp`
(random kills). Interesting assertions: `undo_logical == 300` after a loser with 300 operations;
`== 95` after a rollback killed at its 25th CLR (120 - 25); `== 70` after a recovery killed at its 30th CLR;
`undo_physical >= 2` after a kill in the middle of a split.

## Interview angles
- "Why repeat history for losers too?" So that undo starts from the exact pre-crash state, which is what
  its records describe, and so the same undo code serves runtime aborts and recovery.
- "What if the system crashes during recovery?" Redo is idempotent thanks to page LSNs; undo progress is
  logged as CLRs and never undone, so the next recovery continues where this one stopped. Tested by killing
  recovery after its 30th CLR.

## M3 changes to UndoRecord
- Physical undo: takes the checkpoint latch shared and the page's **write latch** (raw `WLatch`, because a
  guard with `BeginWrite` would log an undoable PAGE_WRITE) around the memcpy, the CLR_PAGE append and
  the page LSN update.
- Logical undo: sets `txn->compensation_undo_next = record.undo_next`; the tree writes the closing CLR
  itself at the end of the inverse operation, while it still holds its latches (same reason as OP_END).
  `UndoRecord` appends a CLR itself only if the inverse operation changed nothing (no page, no race).
## M5: two fixes found by the 4-thread crash tests

### 1. Undo unfinished operations first
Before: one newest-first pass over all losers' records. Counter-example (now
`RecoveryTest.UnfinishedOperationsAreUndoneBeforeLogicalUndo`):

```mermaid
sequenceDiagram
    participant B as loser B
    participant A as loser A
    participant L as B's leaf [120 130 140]
    B->>L: insert 135: PAGE_WRITE logged, still latched (crash comes before OP_END)
    A->>A: insert 151, 152 (split to the right, never touches L)
    Note over B,A: crash
    A->>L: recovery undoes A first (newer): Remove(151) underflows, BORROWS 140 from L
    B->>L: then B's physical undo restores L's old bytes: 140 is back in L, and in its neighbour
```
Physical undo assumes nobody changed the page since; during normal running that held (latches), but
recovery's own logical undos are new operations. Now phase 3a undoes every loser's trailing page
writes (its unfinished operation) first, in newest-first order, skipping over CLR_PAGEs; phase 3b
does everything else as before.

**Library analogy.** Before re-shelving books by catalogue (logical undo), first put every
half-moved book back exactly where its mover left it (physical undo) - otherwise a clerk re-shelving
by catalogue may slide a book into a box that is later "restored" from an old photo.

How it was found: the stress run showed "one key of an unacknowledged transaction left behind" and
"key outside parent range"; the saved crashed files replayed deterministically; the log showed the
order. The bug existed since M3; the M4 binary passed 360 runs where the M5 one failed 3 (timing).

## M9 changes
- Line 181: during the scan, any checkpoint record raises `max_txn_id` to its `next_txn_id - 1`. Without it, a full
  scan of a truncated log (no master record) could find no transaction ids at all and start again at 1. Ids appear in
  row tombstones on data pages, so a reused id could make a new transaction mistake an old deletion for its own.
  Test: `TxnLoggingTest.TransactionIdsAreNotReusedAfterTruncation` (deletes the master record), checked by removing
  the line (the test fails).
- The comment on the full-scan fallback now says why it is still safe: the log's head is only cut at a quiet checkpoint,
  which is then the first record.
