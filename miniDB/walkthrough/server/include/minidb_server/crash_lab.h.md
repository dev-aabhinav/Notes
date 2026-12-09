# Walkthrough: `server/include/minidb_server/crash_lab.h` (M7, ADR 0033)

**Library analogy.** In a back room there is a practice library with 20 money boxes. An assistant moves
coins between boxes, writing every move in the register first. At a random moment the lights are cut,
mid-move. A new assistant comes in, reads the register, finishes what was committed, undoes what was not,
and counts the coins: always exactly 20,000. Visitors watch through a window; the real library is never
touched.

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> starting: Start()
    starting --> running: worker prints "ready"
    running --> recovering: SIGKILL after 0.3-1.5 s
    recovering --> done: total 20000, table and index agree
    recovering --> failed: anything else
    starting --> failed: worker never started
    done --> starting: Start() after the 10 s cooldown
    failed --> starting: Start() after the cooldown
```

- `CrashLabOptions` (line 35): worker path, the lab's database prefix, delay range, cooldown.
- `Status` (line 48): everything the dashboard shows: phase, the run's log, how many transfers were
  committed before the kill, recovery's numbers (losers, undo steps, torn tail), the total, the verdict,
  and counts of verified / failed runs since the server started.
- `Start` (line 73) returns false with a reason instead of throwing: "already running", "cooling down",
  "worker not found" are normal answers (409 / 503), not errors.
- `GetStatus` returns a **copy** under the mutex, so the API can serialize it without holding the lock.
- `runner_`: one thread per run. `Wait()` joins it (tests, shutdown).

**Header comment, lines 18-21:** the two rules that make spawning from a multithreaded server safe
(async-signal-safe calls only between fork and exec; `PR_SET_PDEATHSIG`), explained in the `.cpp` walkthrough.
