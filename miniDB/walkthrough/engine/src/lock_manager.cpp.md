# Walkthrough: `engine/src/lock_manager.cpp` (M4)

## Constructor / destructor / DetectorLoop (lines 10, 17, 29)
The detector thread runs `DetectorLoop`: `stop_cv_.wait_for(lock, interval_, [this] { return stop_; })`
sleeps for the interval or until told to stop (**C++ feature: `wait_for` with a predicate**: returns early
if the predicate becomes true, and handles spurious wake-ups). The destructor sets `stop_`, notifies, and
`join`s: a `std::thread` must be joined before it is destroyed, otherwise `std::terminate`.

## CanGrant (line 44): FIFO grant rule
Walk the queue from the front:
- every request **before** ours (granted or waiting) must be compatible with our mode, and if it is upgrading,
  its target mode too: we may not overtake an earlier incompatible request;
- requests **after** ours matter only if granted (an upgrade can make a later request "granted").
Test `LaterReaderDoesNotOvertakeWaitingWriter` shows why: without FIFO a stream of readers could keep a
writer waiting forever (starvation). Mutation testing: dropping the FIFO check made exactly that test fail.

## CanUpgrade (line 64)
An upgrade only waits for the OTHER granted requests: the upgrader already holds part of the lock, so
letting it wait behind newcomers would deadlock it with them.

## Lock (line 73)
```cpp
if (txn->deadlock_victim) throw;                  // victims fail fast
std::unique_lock<std::mutex> lock(latch_);
Queue& q = table_[resource];                       // created on first use
if (held covers mode) return;
if held: upgrade (find our request, upgrading = true, upgrade_to = LockJoin(held, mode))
else:    append a new request
while (!ready()) {
    if (txn->deadlock_victim) { withdraw the request or the upgrade; notify; throw TransactionAbortedError; }
    q.cv.wait(lock);
}
mark granted (or switch to the upgraded mode); txn->locks[resource] = mode;
```
- `std::unique_lock` (not `lock_guard`): `cv.wait` needs to unlock and relock it.
- The victim check is inside the wait loop: the detector sets the flag and notifies this queue, the waiter
  wakes, sees it, cleans up and throws. Withdrawing and notifying matters: our withdrawn request may have
  been what others were waiting behind.
- `num_waits_` counts how often a lock was not immediately available.

## ReleaseLocked / Unlock / ReleaseAll (lines 126, 142, 148)
Remove the transaction's request; if the queue is empty, erase it (nobody can be sleeping on its cv, since
every sleeper has a request in it); otherwise `notify_all`. `ReleaseAll` copies the resource list first
because releasing erases entries from `txn->locks` while we iterate.

## RunDeadlockDetection (line 174)
1. **Waits-for graph**, under `latch_`: for every waiting request (or upgrade), an edge to every other
   transaction that blocks it: a granted incompatible request, an incompatible upgrade, or (FIFO) an
   incompatible waiting request ahead of it. `std::map`/`std::set` keep the order deterministic.
2. **Cycle search** with depth-first search, colours 0/1/2 (unvisited / on the current path / finished). An edge
   to a node with colour 1 is a back edge: the cycle is the path from that node to here.
   **C++ feature: a recursive lambda** through `std::function<bool(txn_id_t)> dfs = [&](...) { ... dfs(next) ... }`
   (a plain lambda cannot refer to itself).
3. **Victim** = the largest id in the cycle (youngest: probably least work lost). Set `deadlock_victim`, notify
   the queue it waits in, and search again: a victim is skipped from then on, and other cycles may remain.

Cost: O(waiting requests x queue length) per round, every 20 ms. Fine for a demo; large systems detect on
wait (the waiter checks for a cycle when it blocks) or use timeouts.

## Tests (`lock_manager_test.cpp`)
Compatibility matrix; shared locks together; X waits for S; covering; FIFO; upgrade waits; two-way deadlock
(victim = younger); upgrade deadlock on one key; three-way cycle found by the background thread; intention
locks (writers share a tree, scans wait for writers); a victim fails fast.

## M7 changes
- Line 102: publish `lock_wait` (transaction, resource) when a request has to wait, once per request.
- Line 254: publish `deadlock` with the victim.
Both run while the lock manager's mutex is held. The M4 rule "the lock manager's mutex is never held while
calling anything else" now has one exception, the event log, which is safe because the event log's mutex
is a leaf: it never calls anything or waits for anything while held.
