# Walkthrough: `server/CMakeLists.txt` (M7)

**Library analogy.** The server needs one tool from outside the library (an HTTP toolkit). The build
fetches that exact edition (a pinned tag), never "whatever is newest", so the same build instructions
always produce the same building.

```mermaid
flowchart LR
    H["cpp-httplib v0.18.3 (header only, fetched)"] --> LIB
    ENG["minidb_engine"] --> LIB["minidb_server_lib: json, visitors, seed, crash_lab, api"]
    LIB --> SRV["minidb_server (main.cpp)"]
    LIB --> T["server_tests"]
    ENG --> W["minidb_crashlab (worker)"]
    W -.->|"path baked in: MINIDB_CRASHLAB_BIN"| T
```

- Lines 5-16: **FetchContent** downloads cpp-httplib at configure time. `GIT_SHALLOW` fetches only that
  commit. `FetchContent_Populate` (instead of `FetchContent_MakeAvailable`) only downloads, without
  running the library's own CMake project: we need one header, not its options and install rules.
- Line 19: everything except `main()` is a static library, so the tests can run the real server inside
  the test process (bind to port 0, serve on a thread).
- Line 28: **`SYSTEM`** include directory: the compiler treats it like a system header and does not warn
  about code inside it. Our CI builds with `-Werror`; a warning in someone else's header must not fail it.
- Lines 35-38: the crash-lab worker is a separate executable. It links only the engine (not the server)
  and borrows `table_test_util.h` from the engine tests to check that table and indexes agree.
- Line 45: **generator expression** `$<TARGET_FILE:minidb_crashlab>`: CMake replaces it with the worker's
  real path at build time (which differs per build directory). The test gets it as a string macro.
  Line 46 makes sure the worker is built before the tests.
- Lines 48-54: under TSan, the same suppressions and `halt_on_error` as the engine tests.

**What breaks if the tag is not pinned:** a new httplib release could change an API or add warnings, and a
build that worked yesterday fails today with no change on our side.

## M8 changes
`src/load_test.cpp` joins `minidb_server_lib`.

## M9 changes
`src/checkpointer.cpp` joins `minidb_server_lib`.
