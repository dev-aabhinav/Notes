# Walkthrough: `engine/CMakeLists.txt`

## What this file is for
It defines the storage engine **library** and its **test program**. Everything else in miniDB
(benchmarks now, the SQL layer and server later) links against this one library, so engine code is
compiled once and shared.

## Block by block

```cmake
add_library(minidb_engine
    src/disk_manager.cpp ... src/extendible_hash_table.cpp)
```
- `add_library` without `SHARED` builds a **static library** (`libminidb_engine.a`): an archive of
  compiled `.o` files copied into each program that links it. We chose static because it is simpler
  to ship (one self-contained binary in Docker) and lets the compiler optimise across calls.
- Only `.cpp` files are listed. Headers are not compiled on their own; they are pulled in by
  `#include`. Header-only pieces (`page.h`, `page_guard.h`, `lru_cache.h`) need no entry.
- **Forget to list a new `.cpp`** and you get "undefined reference to ..." at link time.

```cmake
target_include_directories(minidb_engine PUBLIC include)
```
Adds `engine/include` to the compiler's include search path. `PUBLIC` means: this library needs it,
**and** anything that links `minidb_engine` gets it too. That is why tests and benchmarks can write
`#include "minidb/b_plus_tree.h"` without setting paths themselves. (`PRIVATE` would apply only to
the library; `INTERFACE` only to users of it.)

Why the extra `minidb/` folder inside `include/`? So includes are namespaced: `"minidb/page.h"`
cannot collide with some other library's `page.h`.

```cmake
add_executable(unit_tests tests/....cpp ...)
target_link_libraries(unit_tests PRIVATE minidb_engine GTest::gtest_main)
```
- All test files go into **one** test binary. Faster to build and run than ten separate ones.
- `GTest::gtest_main` provides a ready-made `main()` that runs every `TEST(...)`. That is why our
  test files have no `main`.

```cmake
gtest_discover_tests(unit_tests WORKING_DIRECTORY ${CMAKE_BINARY_DIR})
```
After building, CMake runs `unit_tests --gtest_list_tests` and registers each test as its own
`ctest` entry. Benefits: `ctest -j4` runs tests in parallel, and a failure is reported by name.
`WORKING_DIRECTORY`: tests create temporary `.db` files; this keeps them inside `build/` instead of
your source tree (and `.gitignore` ignores `*.db` anyway).

Edge case: since tests run in parallel as separate processes, two tests must never use the same
`.db` file name, or they would corrupt each other's file. The ported tests avoid this by building the
name from a prefix, the process id (`getpid()`) and the test's own name, e.g.
`bpm_test_4120_FetchAfterEviction.db` (see `SetUp()` in `buffer_pool_manager_test.cpp`).

```cmake
add_executable(tree_shape tools/tree_shape.cpp)
```
A small diagnostic tool (tree height, leaf count, fill factor after N inserts). Built only when
benchmarks/tools are enabled.

## M2 changes
- Library gains `log_record.cpp`, `log_manager.cpp`, `page_guard.cpp`, `transaction_manager.cpp`,
  `recovery_manager.cpp`, `database.cpp`.
- Tests gain `wal_test.cpp`, `recovery_test.cpp`, `crash_recovery_test.cpp` (127 tests in total).
- New tool `crash_test` (`tools/crash_test.cpp`) with `target_include_directories(crash_test PRIVATE tests)`
  so it can include `crash_workload.h`, the loop shared with the unit test. `PRIVATE`: only this tool sees
  the tests folder.

## M3 changes
- `tests/concurrency_test.cpp` added; `unit_tests` and `crash_test` link `Threads::Threads`
  (`find_package(Threads)` is in the top-level CMakeLists): on Linux this adds `-pthread`.
- Under `ENABLE_TSAN`, `gtest_discover_tests(... PROPERTIES ENVIRONMENT "TSAN_OPTIONS=suppressions=...")`
  gives every test process the suppression file and `halt_on_error=1` (any report fails the test).

## M4 changes
- Library gains `lock_types.cpp`, `lock_manager.cpp`, `transactional_tree.cpp` and links `Threads::Threads`
  **PUBLIC** (the lock manager starts a thread, so everything that links the engine needs `-pthread`).
- Tests gain `lock_manager_test.cpp`, `isolation_test.cpp` (159 tests in total).
## M5
New library sources: `schema.cpp`, `key_codec.cpp`, `slotted_page.cpp`, `table_heap.cpp`,
`catalog.cpp`, `table_manager.cpp`. New tests: `b_plus_tree_bytes_test.cpp`, `schema_test.cpp`,
`table_heap_test.cpp`, `catalog_test.cpp`.

## M6
`src/sql/*.cpp` (lexer, parser, expression, binder, stats, executor, planner, session); tests
`sql_parser_test`, `sql_test`, `sql_differential_test`; the `minidb_sql` tool (always built).

## M7 changes
`src/events.cpp` and `src/sql/deadline.cpp` join the library; `tests/events_test.cpp` and
`tests/sql_policy_test.cpp` join `unit_tests`.

## M9 changes
`tests/txn_logging_test.cpp` joins `unit_tests`.
