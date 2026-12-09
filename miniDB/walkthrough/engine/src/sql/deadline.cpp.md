# Walkthrough: `engine/src/sql/deadline.cpp` (M7)

- Lines 52-54: three `thread_local` variables in an anonymous namespace (private to this file): whether a
  deadline is active, the deadline, and the timeout (for the message).
- Constructor (line 59): `active` only for a positive timeout; deadline = now + timeout, on `steady_clock`
  (a duration must not jump when the wall clock is adjusted; see `events.cpp.md`).
- Destructor (line 66): switch off. It runs on every exit path, including exceptions (RAII), so a timeout
  can never leak into the thread's *next* statement.
- `CheckDeadline` (line 69): one boolean test when inactive. When active, one `steady_clock` read, which on
  Linux needs no system call (the vDSO). That is why it can be called once per row. (Not measured
  separately: the M6 benchmarks run without a deadline; the visitor path is measured in M9.)
- Line 71 sets `tl_active = false` **before throwing**. Cleanup code that runs while the exception
  travels (rollback, which can walk executors) might call `CheckDeadline` again; it must not throw a
  second exception during unwinding (that would call `std::terminate`), and the user should see the
  message once.

**Test:** `sql_policy_test.cpp`, `LongStatementsTimeOut`: a 9-million-pair join stops with
"statement timed out after 200 ms" in under 2 s; the session works afterwards; inside a transaction the
timeout rolls the transaction back.

**What breaks if line 71 is removed:** a second `QueryError` could be thrown from code running during
stack unwinding. If that happens inside a destructor, the program terminates.
