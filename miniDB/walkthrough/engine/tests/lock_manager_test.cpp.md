# Walkthrough: `engine/tests/lock_manager_test.cpp` (M4)

Unit tests of the lock manager, with real threads blocking on real locks.

**Technique: wait for a condition, never just sleep.** `WaitUntil([&] { return lm.NumWaiting() == 1; })`
polls until the other thread is provably blocked inside `Lock` (5 s limit). Asserting after a fixed sleep
would pass or fail depending on scheduling; waiting for the observable state is deterministic. Deadlock tests
use `LockManager lm(0ms)` (no background thread) and call `RunDeadlockDetection()` at a known moment.

| Test | Proves |
|---|---|
| `LockTypesTest.CompatibilityMatrix` | matrix, covering, S + IX -> X |
| `SharedLocksAreGrantedTogether` | S + S do not block |
| `ExclusiveWaitsForSharedHolder` | X waits until the S holder releases |
| `AlreadyHeldStrongerModeReturnsImmediately` | covering; ReleaseAll empties the lock set |
| `LaterReaderDoesNotOvertakeWaitingWriter` | FIFO: writer granted before a later reader (order counter) |
| `UpgradeWaitsForOtherReaders` | S -> X waits for other S holders |
| `DeadlockAbortsTheYoungestTransaction` | 2-cycle; victim id 2; the other finishes |
| `UpgradeDeadlockIsDetected` | two readers both upgrading: one victim (the younger) |
| `BackgroundDetectorBreaksThreeWayCycle` | 3-cycle found by the 10 ms thread; exactly one victim |
| `IntentionLocksLetWritersShareATreeButBlockScans` | IX + IX together; S on the tree waits for both writers |
| `VictimFailsFastOnLaterRequests` | a victim's next request throws immediately |
