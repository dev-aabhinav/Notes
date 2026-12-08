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
