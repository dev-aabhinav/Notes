# Walkthrough: `engine/tests/crash_recovery_test.cpp` (M2)

Two GoogleTest wrappers around `RunCrashLoop` (see `crash_workload.h.md`):

| Test | Options | Asserts |
|---|---|---|
| `RandomKillsPreserveCommittedDataAndTreeInvariants` | 30 iterations, seed 2026 | no error, 30 kills, progress made |
| `RandomKillsWithSimulatedPowerLoss` | 30 iterations, seed 7, power loss | same |

Each prints what it exercised, e.g. `30 kills, 242 transactions decided, 26 recoveries with losers, 2
killed mid-operation, 0 torn tails` (kill only) and `... 21 torn tails` (power loss). About one second each.

**Does it really catch bugs?** Mutation testing during M2: removing the commit fsync, removing the WAL
rule, making redo skip the after-image, or skipping logical undo each made several tests fail (ADR 0020).
The plain-kill loop alone did not catch the missing commit fsync in that run, because a SIGKILL does not
lose data already handed to the OS; the power-loss loop did. That is the reason both modes exist.

## M3 changes
- `RandomKillsWithFourConcurrentThreads` and `RandomKillsWithFourThreadsAndPowerLoss`: 4 workload threads,
  64-frame child pool, 25 kills each. Several operations can be half-done at the kill.
- `KillWindowUs()`: 8x wider kill window when compiled with a sanitizer (`__SANITIZE_THREAD__` /
  `__SANITIZE_ADDRESS__` are predefined by GCC in those builds).
- **Evidence the 4-thread test matters:** with OP_END logged after the latches are released (a deliberate
  bug), `crash_test 300 0 1 20000 4` failed on its first kill with "keys not sorted"; seeds 2 and 3
  passed, so detection is probabilistic. The correct code passed all three seeds.
- **An unexplained failure, recorded honestly:** once, in a full parallel ASan run, the 4-thread power-loss
  test failed without its output being captured. It did not reproduce in 4 more full ASan runs, 26 stress
  runs under 4x load, 900 ASan tool kills and over 3,000 Release kills; one TSan failure in the same test was
  traced to "no progress" and fixed by `ensure_progress`, the most likely explanation for the ASan one too.
  CI runs ctest with `--output-on-failure`, so a recurrence will be diagnosable.