# Walkthrough: `engine/tools/crash_test.cpp` (M2)

```
./build/crash_test [iterations=200] [power_loss=0|1] [seed=1] [max_delay_us=25000]
```
Runs the same `RunCrashLoop` as the unit test with more iterations and prints a summary: kills,
transactions decided, how often the unacknowledged transaction had committed, recoveries with losers,
with physical undo (killed mid-operation), with a torn tail, recovery time p50/p99/max, log scanned per
recovery. Exit status 0 = PASS.

Measured (`bench/results/crash_test_2026-12-08.md`, shared VM): 1,000 kills PASS and 1,000 kills with
power loss PASS; recovery median 1.147 ms (kill only) and 1.319 ms (power loss).

## M3 change
Fifth argument `threads` (default 1); with more than one thread the child pool is 16 frames per thread.