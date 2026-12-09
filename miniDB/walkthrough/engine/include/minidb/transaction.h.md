# Walkthrough: `engine/include/minidb/transaction.h` (M2)

**Analogy.** A librarian's job ticket: a number, and the line number of the last register entry written
for this job (so the job's entries can be found again, newest first).

```cpp
enum class TransactionState { kRunning, kCommitted, kAborted };

struct Transaction {
    explicit Transaction(txn_id_t txn_id) : id(txn_id) {}
    txn_id_t id;
    lsn_t prev_lsn = kInvalidLsn;
    TransactionState state = TransactionState::kRunning;
    bool compensating = false;
};
```
- `prev_lsn` is the head of the transaction's backward chain of log records (updated by
  `LogManager::Append`). Rollback starts here.
- `compensating` is true only while rollback runs an inverse operation (e.g. `Remove` to undo an
  `Insert`). The B+ tree checks it and does **not** write an `OP_END` for such an operation, because
  rollback writes a `CLR` for it instead. If an `OP_END` were written for a compensation, a later
  rollback (after a crash) would undo the undo, re-inserting data that should be gone.
- A `struct` with public members because it is plain bookkeeping; M4 adds lock sets and isolation state
  and will likely turn it into a class.

**No isolation yet:** two running transactions can see and overwrite each other's changes. Tests keep
concurrent transactions on disjoint keys until strict 2PL arrives in M4.

## M3 changes
- `std::atomic<lsn_t> prev_lsn`: written by the thread running the transaction, read by a checkpoint in
  another thread.
- `std::atomic<bool> end_logged`: set (under the log mutex) when COMMIT or ABORT is appended; the checkpoint
  skips such transactions.
- `lsn_t compensation_undo_next`: while rollback runs an inverse operation, the `undo_next` for the CLR that
  the tree writes at the end of that operation (still holding its latches).

## M4 changes
- `IsolationLevel isolation` (constructor argument, default SERIALIZABLE).
- `std::unordered_map<ResourceId, LockMode, ResourceIdHash> locks`: what the transaction holds. Only the
  owning thread touches it, always inside a LockManager call (under its mutex).
- `std::atomic<bool> deadlock_victim`: set by the detector thread; atomic because another thread writes it.