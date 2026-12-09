# Walkthrough: `server/src/crashlab_worker.cpp` (M7)

**Library analogy.** The practice library's assistant (see `crash_lab.h.md`): in `work` mode they move coins
forever until the lights go out; in `recover` mode a new assistant reads the register, repairs, counts and
reports.

## Protocol (lines 14-18)
Plain text, one `key value` per line on stdout, read by the server: `ready`, `committed N`, then in recover
mode `recovery_ms`, `losers`, `undo_logical`, ..., `log <line>`, `total`, `rows`, `consistent`, `verdict`.
Text lines instead of JSON: trivial to produce and to parse, and readable when run by hand.

## `Out` (line 40)
Writes a line and **flushes**. stdout to a pipe is fully buffered by default (4 KB or more); without the
flush, lines would sit in the worker's memory and vanish with the SIGKILL, and the server would never see
"ready".

## `CreateAccounts` (line 53)
20 accounts of 1,000 and a UNIQUE index, through SQL, each statement checked (`Must` throws). The server
deletes the lab's files before each run, so this runs every time; the line `created 20 accounts of 1000`
appears in the run's log.

## `Work` (line 63)
- `Database db(prefix)`: a real database with fsync on: it is about to be killed for real.
- 4 threads, each with its own `Session`, run `BEGIN; UPDATE -x; UPDATE +x; COMMIT;` between random
  accounts forever. A deadlock victim's script fails and is simply not counted (it was rolled back).
- **`.detach()`** (line 82): the threads are never joined. Normally that is a bug (a detached thread can
  outlive the objects it uses); here the process never ends normally, it is killed, so nothing is ever
  destroyed while they run.
- The main thread prints `committed N` every 50 ms.

## `Recover` (line 90)
1. `Database db(prefix)`: **opening the database is recovery** (analysis, redo, undo, then a checkpoint).
   `LastRecovery()` gives recovery's own statistics and log lines (M2), which are printed.
2. Sum all balances by scanning the heap directly, count rows.
3. `CheckTableConsistency` (line 118, shared with the engine tests): every row is in the index and every index
   entry points at a matching row.
4. Verdict: total exactly 20,000, 20 rows, consistent. Exit code 0 or 1 (the server checks both).

**Why the total proves something.** Each transfer subtracts and adds the same amount *in one transaction*.
If recovery kept half of a transaction (one UPDATE without the other), the total would be off by that
amount. If it lost a committed transaction, the total would still be 20,000, so the total alone cannot show
lost commits; the engine's crash tests (M2-M5) check those with acknowledged-commit logs. The lab is a
demonstration of atomicity under a real kill, and says so.

## `main` (line 130)
Usage check; any exception becomes `verdict FAILED: <message>` and exit 1, so the server always gets a
verdict line rather than a silent death.
