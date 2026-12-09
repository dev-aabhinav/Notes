# Walkthrough: `server/src/crash_lab.cpp` (M7)

## `Spawn` (line 31): starting a program from a multithreaded server
```mermaid
sequenceDiagram
    participant S as server (runner thread)
    participant C as child
    S->>S: pipe2(O_CLOEXEC), build argv (allocates, so BEFORE fork)
    S->>C: fork()
    C->>C: prctl(PR_SET_PDEATHSIG, SIGKILL), exit if getppid() changed, clear signal mask
    C->>C: dup2(pipe, stdout), dup2(pipe, stderr), close the pipe ends
    C->>C: execv(minidb_crashlab, [work|recover, prefix])
    S->>S: close the write end, read lines from the read end
```
- **Why only async-signal-safe calls after `fork`.** `fork` copies the whole memory but only the calling
  thread. If another thread held the `malloc` lock (or any mutex) at that instant, the child's copy of that
  lock is held forever by a thread that does not exist in the child. One `new` in the child could hang it.
  So the child only makes plain system calls (`prctl`, `dup2`, `close`, `execv`, `_exit`), and `argv` is
  built before the fork. `execv` then replaces the whole program, and the problem disappears.
- **`O_CLOEXEC` on the pipe (line 36).** Every descriptor of ours is closed by `execv`; `dup2` puts the write
  end on the child's stdout/stderr *without* the flag, so only those survive. Before the fix found while
  writing this walkthrough, the worker inherited the server's open `minidb.db` and `minidb.wal` (seen in
  `/proc/<pid>/fd`). Now the engine opens every file with `O_CLOEXEC` too.
- **`PR_SET_PDEATHSIG` (line 45).** Linux sends the child SIGKILL when its parent *thread* exits. Here the
  parent thread is the runner thread, and every child is reaped before that thread ends, so the signal only
  fires if the server dies. Line 48: if the server died between `fork` and `prctl`, the signal would never
  come; `getppid()` has then changed (the child was re-parented), so the child exits at once.
- **`_exit(127)` after a failed `execv`** (not `exit`): `exit` would run the copied server's atexit handlers
  and flush its copied stdio buffers, doing the parent's cleanup twice.

## `ReadLines` (line 62)
`poll` with a timeout, then one `read` of up to 4 KB; splits complete lines and keeps the rest in `pending`.
`read` returning 0 means the child closed its end (it exited or was killed): `*eof`.

## `Reap` (line 82)
`waitpid` for the child. Without it every finished child stays a **zombie** (an entry in the process table
holding its exit status) until the server exits.

## `Start` (line 123)
Under the mutex: refuse if running, cooling down, or the worker binary is missing (`stat` + execute bit).
Join the previous run's thread (finished already), reset `Status` but keep the run counters, start the thread.

## `RunOnce` (line 171): one run
1. **Fresh lab database** (line 183): delete the lab's files. A reused lab database would grow its never-truncated
   log with every run of a public demo (fixed while writing these notes; the server test checks that the
   second run starts fresh).
2. Spawn `work`. Wait up to 20 s for `ready` **and** a first `committed N` > 0, so the kill always lands on a
   database with real transactions in flight.
3. Sleep a random 300-1,500 ms (reading progress lines meanwhile), then `kill(pid, SIGKILL)` (line 220) and reap.
   `WIFSIGNALED && WTERMSIG == SIGKILL` confirms it really died by the signal.
4. Spawn `recover`. Parse its `key value` lines into `Status`; forward its `log ...` lines into the run's log.
   Give up after 60 s.
5. Verdict (line 259): the worker said `verdict ok` **and** exited with status 0.
Any exception: phase `failed`, logged. The thread never throws out (that would terminate the server).

**Concurrency.** The runner thread writes `status_` under `mu_`; the API reads copies via `GetStatus`.
`Log` takes the mutex only to append, then publishes the event outside it (event log mutex is a leaf anyway,
but holding two locks when one suffices is avoidable).

## C++ / POSIX first used here
- **`fork` + `execv`**, **`pipe2`**, **`dup2`**, **`poll`**, **`prctl(PR_SET_PDEATHSIG)`**, **`getppid`**,
  **`WIFSIGNALED` / `WTERMSIG` / `WIFEXITED` / `WEXITSTATUS`**: process creation, redirection, waiting for
  input with a timeout, and decoding how a child ended. (`fork`, `kill`, `waitpid`, `_exit` appeared in
  M2's crash tests, which fork *without* exec, in a single-threaded test process, where it is safe.)

## What breaks if removed
- Without `waitpid`: zombies accumulate, one per run.
- Without the cooldown: anyone could start runs back to back and keep a CPU busy.
- Building `argv` after the fork: works almost always, hangs rarely. The worst kind of bug.
