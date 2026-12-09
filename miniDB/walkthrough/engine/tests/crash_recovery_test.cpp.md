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
  **Solved in M4:** CI caught it with output ("iteration 22, thread 1: contents match neither 128 nor 129
  finished transactions"). Cause: `LogManager::Sync` published `durable_end_` before telling the test's
  observer, so the simulated power cut could remove a commit that was really durable. Fixed by swapping
  the two lines; a deterministic test now covers it (`wal_test.cpp.md`). A test-only bug, not a durability
  bug, and "no progress" was not the explanation after all.

## M4 additions: bank transfers with locks + kills
`RunBankCrashLoop`: 20 accounts of 1,000; the child runs 4 teller threads doing SERIALIZABLE transfers through
`TransactionalTree` (deadlock victims retry, 1 in 8 transfers aborted on purpose); killed at a random time
(every other iteration after at least one commit); optional power loss. After every kill a recovered copy
must sum to exactly 20,000 with no negative balance and a valid tree. A transfer applied halfway, a lost
commit, or a rollback that clobbered another transfer would all change the sum.
`MINIDB_BANK_KILLS` overrides the 20 kills (300 + 300 recorded in `bench/results/bank_crash_test_2026-12-09.md`).
`LogFailure` appends any failure to `crash_test_failures.log` (see the M3 note on the unexplained failure).
## M5: tables with indexes under kill -9

`RunTableCrashLoop`: table `orders(id, customer, amount)`, UNIQUE index on id, index on (customer,
amount), 40 rows of 100. Four threads, READ COMMITTED: pick two rows through the customer index,
delete them (checking `Delete` returned the same ids - the ABA check), insert two new rows with new ids
and amounts that add up to the same sum; 1 in 10 also tries a duplicate id (must throw, else the child
aborts and the test fails); 1 in 8 rolls back. After every kill (and with power loss in the second test):
row count, sum of amounts and heap/index consistency all exact.

Also: the two 4-thread random-kill tests found two recovery bugs in M5 (see `recovery_manager.cpp.md`
and `log_manager.cpp.md`); both now have deterministic tests in `recovery_test.cpp`.

## M9 changes
The bank and table crash loops use `SimulatePowerLoss` and record the starting durable end as an LSN.
