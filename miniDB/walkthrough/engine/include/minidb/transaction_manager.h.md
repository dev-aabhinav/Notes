# Walkthrough: `engine/include/minidb/transaction_manager.h` (M2)

## What it is for
Begin, commit and abort transactions; keep the list of running ones for checkpoints and recovery.

```mermaid
stateDiagram-v2
    [*] --> Running: Begin() writes BEGIN
    Running --> Committed: Commit() writes COMMIT and fsyncs (the commit point)
    Running --> Aborted: Abort() undoes newest-first, then writes ABORT
    Running --> Loser: crash
    Loser --> Aborted: recovery undo, then ABORT
```

## Members
```cpp
Transaction* Begin();
void Commit(Transaction* txn);
void Abort(Transaction* txn);
std::vector<std::pair<txn_id_t, lsn_t>> ActiveTransactions() const;
Transaction* Adopt(txn_id_t id, lsn_t last_lsn);   // recovery: rebuild a loser
void FinishRollback(Transaction* txn);              // ABORT + forget
txn_id_t NextTxnId() const; void SetNextTxnId(txn_id_t);
private:
std::map<txn_id_t, std::unique_ptr<Transaction>> active_;
```
- **Ownership:** the manager owns every running `Transaction` (`unique_ptr` in a map). Callers get a raw,
  non-owning pointer that is valid until `Commit`/`Abort` returns. This is the BusTub-style contract;
  the alternative (returning a `unique_ptr` to the caller) would make the manager's list of running
  transactions point at objects it does not control.
- `std::map` (ordered) rather than `unordered_map`: checkpoints list transactions in id order, which makes
  logs and tests deterministic. A handful of entries, so the O(log n) cost is irrelevant.
- `NextTxnId` is restored after a crash from the checkpoint record and the highest id seen in the log, so
  ids are never reused (a reused id would merge two transactions' log chains in a later recovery).

## M3 changes
`mutable std::mutex mu_` protects the map of running transactions and the id counter. `mutable` lets const
methods (`ActiveTransactions`, `NextTxnId`) lock it: locking does not change the object's logical state.

## M4 changes
Constructor takes an optional `LockManager*`. `Begin(IsolationLevel)`. `Commit` releases locks **after** the
commit record is durable; `Abort` (through `FinishRollback`) **after** the rollback finished. The locks are
what make logical undo safe: nobody else can have changed a key this transaction wrote.
## M5
`IsActive(id)`: true while the transaction runs or rolls back; false once its COMMIT is durable or
its rollback finished. The table heap reclaims a tombstone only when its deleter is no longer active.

## M7 changes
`SetEventLog(EventLog*)`: where `commit` and `abort` events go, published after the outcome is final.
