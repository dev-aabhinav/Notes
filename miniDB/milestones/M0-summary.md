# M0 summary: repo setup and decisions

## What was built and why
- **miniDB repo set up** (`main`), git identity set in miniDB and Notes.
- **Engine ported from project3** unchanged except a mechanical rename (`index_engine` -> `minidb`
  namespace and include path). Why: the ~100 existing tests become the safety net for everything we
  add (WAL, latches, tables). Rewriting would teach nothing new.
- **Folder layout:** `engine/` (library, tests, tools), `bench/` (benchmarks + saved results),
  `server/`, `web/`, `deploy/` (placeholders), `docs/`.
- **Build:** top-level CMake + per-folder CMake files; options for ASan/UBSan and TSan; tests and
  benchmarks can be switched off (smaller Docker builds later).
- **CI:** GitHub Actions, three jobs (Release, ASan/UBSan, TSan), `-Werror`. First run on commit
  `10ee544`: all three green.
- **Docs:** 16 ADRs (`docs/adr/`), first `ARCHITECTURE.md` (layers, components, on-disk formats for
  B+ tree and hash pages), README with honest status, MIT license.

```mermaid
flowchart LR
    P3[project3 engine + tests + benches] -->|copy + rename namespace| E[miniDB/engine]
    P3 --> B[miniDB/bench]
    E --> C[CMake: release / asan / tsan]
    C --> CI[GitHub Actions: 3 green jobs]
```

## Verified results (run in this milestone)
| Check | Result |
|---|---|
| Release build warnings | 0 (also builds with `-Werror`) |
| Unit tests, Release | 103 / 103 pass |
| Unit tests, ASan + UBSan (Debug) | 103 / 103 pass |
| Unit tests, TSan (Debug) | 103 / 103 pass (trivially: no threads yet) |
| Fresh clone builds and passes | yes |
| GitHub Actions (3 jobs) | success |

No performance numbers were produced in M0. The old results in `bench/results/` are from project3
(dated 2026-11-18 to 11-22, shared 4-vCPU cloud VM).

## Key decisions and trade-offs (details in the ADRs)
| Decision | Trade-off accepted |
|---|---|
| Keep C++17 | Memory-safety risk, offset by sanitizers in CI. |
| cpp-httplib in the engine process | Thread-per-connection does not scale to thousands; fine for a demo; direct access to internals. |
| SSE for live updates | One-way only (that is all we need); one server thread per open stream, so we cap clients. |
| Hand-written parser | More code to grow if the grammar grows; much better errors and fully explainable. |
| Simplified ARIES (steal/no-force) | Most complex recovery option; gives fast commits and a free buffer pool. |
| Strict 2PL + deadlock detection | Readers block writers (unlike MVCC); simple, serializable, pairs with WAL undo. |
| React + TS + Vite, D3 layout, Recharts | Must throttle updates to keep rendering cheap. |
| Fly.io backend | **Proposed only.** Pricing could not be confirmed from official sources (site blocked from the build sandbox; third-party sources disagree on a free allowance). You decide before M10. |
| Vercel frontend | Two origins means CORS must be configured. |
| Supervisor process for crash demo | Two processes, but the kill is a real SIGKILL. |

## How to run it
```bash
git clone https://github.com/dev-aabhinav/miniDB && cd miniDB
cmake -B build -G Ninja && cmake --build build && ctest --test-dir build
cmake -B build-asan -G Ninja -DCMAKE_BUILD_TYPE=Debug -DENABLE_SANITIZERS=ON -DMINIDB_BUILD_BENCH=OFF && cmake --build build-asan && ctest --test-dir build-asan
cmake -B build-tsan -G Ninja -DCMAKE_BUILD_TYPE=Debug -DENABLE_TSAN=ON -DMINIDB_BUILD_BENCH=OFF && cmake --build build-tsan && ctest --test-dir build-tsan
```

## 10 interview questions (with model answers)

**1. Why did you build a database instead of using one?**
In internships I used Postgres and MongoDB as black boxes. When a query was slow or a crash lost
data I could not reason about why. Building pages, a buffer pool, indexes and recovery myself made
those trade-offs concrete: I can now explain why an index helps, why a scan can wreck a cache, and
what `fsync` at commit buys you.

**2. Why C++ and not Rust?**
I had a tested C++ engine and a database needs exact control of memory layout: I cast 4 KB page
buffers directly to node structs. Rust would need `unsafe` for that anyway and a rewrite would add no
database learning. I mitigate C++'s risks by running every test under ASan, UBSan and TSan in CI.

**3. What do your three CI jobs catch that one job would not?**
Release catches compile errors and logic bugs with optimisations on. ASan catches out-of-bounds and
use-after-free that can pass normal tests because freed memory still holds old bytes; UBSan catches
things like signed overflow and misaligned loads from casting raw bytes. TSan catches data races,
which become critical once the buffer pool is multi-threaded.

**4. Why can't you run ASan and TSan in the same build?**
Both replace the allocator and reserve large fixed regions of virtual memory for their shadow
memory, with incompatible layouts. So I have two separate build options and CMake refuses both at once.

**5. Why steal/no-force with ARIES rather than something simpler?**
Steal lets the buffer pool evict dirty uncommitted pages, so a big transaction cannot fill memory.
No-force means commit only waits for a sequential log flush, not for random page writes. The price
is that recovery needs both redo and undo, which is exactly what ARIES provides.

**6. Why SSE and not WebSockets?**
The live feed is one-way, server to browser. SSE is plain HTTP, the browser's `EventSource`
reconnects automatically (important when the crash demo kills the server), and it needs no extra
protocol code. Browser-to-server actions are normal HTTP requests.

**7. Why strict 2PL instead of MVCC?**
It fits in-place updates with WAL undo, gives serializability, and needs no version storage or
garbage collection. The cost is that readers and writers block each other. Postgres and InnoDB use
MVCC to avoid that; it is my main "next step".

**8. Why does the crash demo need a separate supervisor process?**
If the HTTP server lived in the process I kill, nobody would be left to restart it or report what
happened. A tiny supervisor stays up, sends a real SIGKILL to the database child, restarts it, and
streams the recovery log. Simulating a crash in-process would not be honest, because the OS would
not behave as after a real kill.

**9. How do you keep benchmark numbers honest?**
Benchmarks only run from the Release build, never in CI (shared runners are noisy). Every number is
saved in `bench/results/` with date, command, machine specs and raw output, and anything not measured
is written as "not measured yet". I also label numbers from a shared cloud VM.

**10. What would you do differently with more time or a team?**
Use MVCC rather than 2PL, use a more scalable async HTTP server, and probably write the engine in
Rust for memory safety. For hosting I would add replication so a single volume is not a single
point of failure.

## 5 teach-back questions for you (answer in chat)
1. In your own words, what is the difference between `cmake -B build` and `cmake --build build`, and why does the build type default to Release?
2. A test passes in the Release job but fails in the ASan job. Give one realistic reason this can happen in a buffer pool.
3. What does `PUBLIC` in `target_include_directories(minidb_engine PUBLIC include)` do, and what would break if it were `PRIVATE`?
4. Explain "steal" and "no-force" using the library analogy, and why that combination forces recovery to need both redo and undo.
5. Why is the backend hosting ADR still "Proposed", and what two properties must the host have for miniDB to work?
