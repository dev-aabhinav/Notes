# Walkthrough: `server/include/minidb_server/load_test.h` (M8, ADR 0035)

**Library analogy.** A timed drill: four clerks answer as many lookup requests as they can for 5 seconds
(sometimes also shelving a new card), while a supervisor with a stopwatch notes, every quarter second, how many
requests were answered and how long the typical and the slowest-1% took. Only one drill at a time, then a break.

```mermaid
sequenceDiagram
    participant API as POST /api/loadtest
    participant R as runner thread
    participant W as 4 worker threads
    API->>R: Start(workload): 202
    R->>W: start: SQL session each, loop Execute(...)
    loop every 250 ms for 5 s
        R->>W: swap out each worker's latencies (its own mutex)
        R->>R: window: ops/s, p50, p99 -> status_.series
    end
    R->>W: stop, join
    R->>R: totals: ops, ops/s, p50, p99, max, pool hits/misses
```

- `LoadTestOptions`: threads 4, duration 5 s, window 250 ms, cooldown 30 s, at most 1,000 inserts per run.
  Tests shrink duration to 1 s and cooldown to 1 s.
- `Window`: one point of the charts. `Status`: the whole run, copied out under the mutex by `GetStatus`.
- `ValidWorkload`: "read" or "mixed"; the API answers 400 otherwise.
- Same lifecycle pattern as `CrashLab` (M7): `Start` refuses with a reason, one runner thread per run,
  `Wait` joins it.
