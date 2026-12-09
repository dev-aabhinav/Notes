# Walkthrough: `engine/include/minidb/sql/deadline.h` (M7)

**Library analogy.** When a visitor asks for something, the clerk sets an egg timer on their own desk
(2 minutes for a 2 second statement, in library terms). While working, the clerk glances at the timer
after every book. When it rings, they stop, put everything back (rollback), and say "that took too long".
The timer is on the clerk's desk, not handed around with the request, because one clerk handles one
request from start to end.

## The idea
- `StatementDeadline` (line 24) is an RAII object: constructing it starts the timer, destroying it stops
  the timer. `Session::Execute` creates one per statement (see `session.cpp.md`, M7 section).
- `CheckDeadline()` (line 35) is called by executors and DML loops "as they go": once per row produced or
  per pair compared in a join. It reads the clock and throws `QueryError` when time is up.
- The deadline is stored in **`thread_local`** variables, so no constructor of any executor needed a new
  parameter.

```mermaid
sequenceDiagram
    participant S as Session::Execute
    participant D as StatementDeadline (thread_local)
    participant E as executors
    S->>D: construct: deadline = now + 2000 ms
    S->>E: Run(stmt)
    loop each row / pair
        E->>D: CheckDeadline()
    end
    D-->>E: throw QueryError("statement timed out after 2000 ms")
    E-->>S: caught like any SQL error: transaction rolled back
    S->>D: destructor: timer off
```

## What it does not interrupt (line 15)
A **lock wait**. A thread waiting in the lock manager is asleep on a condition variable, not running
executor code, so it never calls `CheckDeadline`. That is acceptable here because visitors cannot block
each other: shared tables are read-only (S locks only, compatible with each other) and each visitor's
own tables are private. Lock waits end by grant or by the deadlock detector.

## C++ features first used here
- **`thread_local`**: a variable with one separate copy *per thread*, created when the thread first uses it.
  Two server threads running two visitors' statements each see their own deadline, with no locking.
  The danger is forgetting that state is per thread: work handed to another thread would not see the
  deadline. Here a statement never leaves its thread.

## Edge cases
- `timeout <= 0` means "no deadline" (the default policy: tests, the shell, the server's own setup).
- Nested `StatementDeadline`s are not supported: the destructor simply switches it off. Statements do not nest.

## What breaks if removed
One visitor's cross join of two 50,000-row tables (2.5 billion pairs) would occupy a server thread for
minutes. With 48 threads, a few such queries would make the API stop responding for everyone.
