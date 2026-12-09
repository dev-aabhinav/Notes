# Walkthrough: `server/src/main.cpp` (M7)

**Library analogy.** Opening and closing the building. Opening: unlock, check the register for anything left
half-done last night (recovery), stock the public shelves if they are empty, clear old visitors' shelves, open
the doors. Closing: stop letting people in, let current visitors finish, tidy up (checkpoint), lock.

## Configuration (start of `Run`)
Environment variables first (containers configure programs that way), then command-line flags override them.
An unknown flag prints usage and exits 2.

## `main` and `Run`
`main` only calls `Run` inside `try`/`catch`: any exception while starting (a data directory that cannot be
created, a database that cannot be opened) prints `miniDB: <reason>` and exits 1, instead of the C++
runtime's "terminate called after throwing an instance of...".

## Signals: block everywhere, wait in one thread
```mermaid
sequenceDiagram
    participant M as main thread
    participant W as watcher thread
    participant H as httplib threads
    M->>M: pthread_sigmask(BLOCK, {TERM, INT}) - inherited by every thread created later
    M->>W: start: sigwait({TERM, INT})
    M->>H: Serve() (blocks)
    Note over W: kill -TERM arrives
    W->>H: server.Stop()
    H-->>M: Serve() returns
    M->>M: join watcher, wait for the crash lab, ~Database = checkpoint
```
- A classic signal *handler* may only call async-signal-safe functions (no `printf`, no locks, no `Stop()`).
  Blocking the signals in every thread and receiving them with `sigwait` in one dedicated thread turns a
  signal into an ordinary function return, after which anything may be called.
- The mask must be set **before** any thread is created (threads inherit it). That is why it is the first
  thing after argument parsing.
- Children inherit the mask too; the crash lab clears it in the child before `exec` (see `crash_lab.cpp.md`).
- Line `if (!signalled) ::kill(::getpid(), SIGTERM)`: if `Serve()` ended by itself (an error), the watcher
  is still waiting in `sigwait`; sending ourselves the signal wakes it so `join` returns.

## Order of objects (and so of destruction)
`Database` -> `VisitorManager` -> `CrashLab` -> `ApiServer`, destroyed in reverse: the API stops first, then the
crash lab finishes its run, the visitor sweeper stops (sessions roll back), and last the database
checkpoints and closes. Each object only uses objects created before it.

## `SelfDir` (line 40)
The crash lab worker is found next to the server binary (`/proc/self/exe`), not via `PATH` or the current
directory, so it works however the server is started.

## C++ / POSIX first used here
- **`pthread_sigmask` + `sigwait`**: block signals for the calling thread (and threads it creates later); wait
  for one synchronously.
- **`std::getenv`**: read an environment variable (`nullptr` if unset).

## M8 changes
A `LoadTest` is created next to the crash lab and passed to the API; shutdown waits for a running load test too.

## M9 changes
A `Checkpointer` is created right after the database is open and seeded, and destroyed (thread stopped) before it.
