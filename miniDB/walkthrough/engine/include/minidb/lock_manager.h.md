# Walkthrough: `engine/include/minidb/lock_manager.h` (M4)

## What it is for
Grants and releases transaction locks for **strict two-phase locking** (2PL): a transaction acquires locks
as it goes (growing phase) and releases them all at the end (strict = only after commit is durable or the
rollback is done).

**Analogy.** The reservation desk. For each book there is a waiting line. You get the book when your
reservation does not conflict with anyone holding it AND nobody ahead of you in line wants something that
conflicts with yours (no cutting in line). Someone who already holds a reading reservation and wants to
upgrade to writing is let through first once the other readers leave. A supervisor walks by every few
milliseconds, looks for people waiting for each other in a circle, and sends the youngest of each circle home.

```mermaid
flowchart LR
    subgraph "queue for key 7"
      G1["T1: S granted"] --- G2["T2: S granted"] --- W1["T3: X waiting"] --- W2["T4: S waiting (behind T3: FIFO)"]
    end
```

## Members
```cpp
class TransactionAbortedError : public std::runtime_error { txn_id_t txn_id; };
```
Thrown to a deadlock victim. The caller must `Abort` the transaction (which undoes it and releases its locks).

```cpp
explicit LockManager(std::chrono::milliseconds detection_interval = 20ms);   // 0 = no detector thread
void Lock(Transaction*, const ResourceId&, LockMode);
void Unlock(Transaction*, const ResourceId&);    // READ COMMITTED's short read locks only
void ReleaseAll(Transaction*);                    // end of commit / abort
int RunDeadlockDetection();                       // one round, returns victims
int NumWaiting() const;                           // tests: "is that thread really blocked?"
```

```cpp
struct Request { Transaction* txn; LockMode mode; bool granted; bool upgrading; LockMode upgrade_to; };
struct Queue { std::list<Request> requests; std::condition_variable cv; };
std::unordered_map<ResourceId, Queue, ResourceIdHash> table_;
```
- **`std::list`** so an iterator to "my request" stays valid while others are added or removed.
- **C++ feature: `std::condition_variable`**: `cv.wait(lock)` atomically releases the mutex and sleeps; it
  wakes on `notify_all()` (or spuriously, which is why waits are always in a `while (!condition)` loop) and
  re-acquires the mutex before returning.
- One condition variable per queue: a release wakes only that queue's waiters, not every waiter in the system.
- `unordered_map` is node-based: a `Queue&` stays valid while other queues are inserted (rehashing moves node
  pointers, not the nodes), so a sleeping waiter's `cv` never moves.

Detector: `std::thread detector_`, stopped through `stop_` + `stop_cv_` (see `.cpp.md`).

## M7 changes
`SetEventLog(EventLog*)`: where `lock_wait` and `deadlock` events go (see `lock_manager.cpp.md`, M7).
