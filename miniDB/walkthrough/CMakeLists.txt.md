# Walkthrough: `CMakeLists.txt` (top level)

## What this file is for

**Analogy.** If the library is the database, CMake is the building contractor's master plan: it
does not build anything itself, it writes instructions (Ninja or Make files) that tell the
compiler which source files make which programs, with which settings. The top-level file is the
plan for the whole site; `engine/CMakeLists.txt` and `bench/CMakeLists.txt` are plans for two wings.

**Technically.** CMake is a *build-system generator*. You run it once (`cmake -B build`) to
produce build files in `build/`, then `cmake --build build` runs the actual compiler. This file sets
project-wide options (C++ standard, warnings, sanitizers, where to find GoogleTest) and then pulls
in the sub-directories.

```mermaid
flowchart LR
    A["CMakeLists.txt (top)"] -->|add_subdirectory| B["engine/CMakeLists.txt<br/>minidb_engine lib, unit_tests, tree_shape"]
    A -->|add_subdirectory, if MINIDB_BUILD_BENCH| C["bench/CMakeLists.txt<br/>6 benchmark programs"]
    B --> D["build/unit_tests"]
    C --> E["build/bench_*"]
```

## Block by block

### `cmake_minimum_required(VERSION 3.16)` and `project(miniDB LANGUAGES CXX)`
- The first line refuses to run on CMake older than 3.16 and switches on that version's behaviour.
  **Remove it** and CMake warns, and may use old, different rules for some commands.
- `project()` names the project and says we only compile C++ (`CXX`). Without `LANGUAGES CXX`,
  CMake would also look for a C compiler, which we do not need.

### Language standard
```cmake
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
```
- `17` adds `-std=c++17`. We need C++17 for `std::optional` (a value that may be absent, used by
  `Find`), `std::shared_mutex` (M3), `if constexpr` and `inline` variables.
- `REQUIRED ON`: if the compiler cannot do C++17, stop with an error instead of silently using an
  older standard. **Remove it** and an old compiler could produce confusing errors deep in the code.
- `EXTENSIONS OFF`: use `-std=c++17`, not `-std=gnu++17`, so GCC-only extensions (like
  variable-length arrays) are compile errors. Keeps the code portable to Clang and MSVC.

### Default build type
```cmake
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()
```
With no build type, CMake compiles with *no* optimisation flags at all. Benchmarks would then be
meaningless. Release gives `-O3 -DNDEBUG`. `NDEBUG` disables `assert()`: that is why sanitizer
builds explicitly use `Debug`, where asserts are active.

### Output directory
`set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})` puts every executable directly in
`build/` instead of `build/engine/` or `build/bench/`. The scripts in `bench/` say
`./build/cache_probe`; **remove this line** and those scripts break because the binary would be in
`build/bench/cache_probe`.

### Warnings
`add_compile_options(-Wall -Wextra -Wpedantic)` turns on most useful warnings: unused variables,
sign/unsigned comparisons, non-standard code. In CI we add `-Werror` (warnings become errors) so
warnings cannot accumulate. We do not put `-Werror` here, because a newer compiler on someone's
laptop might add a new warning and then refuse to build.

### Sanitizers
```cmake
option(ENABLE_SANITIZERS "Build with ASan and UBSan" OFF)
option(ENABLE_TSAN "Build with ThreadSanitizer" OFF)
```
`option()` declares an on/off switch you set with `-DENABLE_SANITIZERS=ON`.

- **AddressSanitizer (ASan)** adds checks around every memory access. Reading one byte past a
  4 KB page buffer, using a page after it was freed, or leaking memory makes the test crash with a
  stack trace. Cost: about 2x slower, 2-3x more memory.
- **UndefinedBehaviorSanitizer (UBSan)** catches C++ "undefined behaviour": signed integer
  overflow, shifting by too many bits, misaligned pointer loads (relevant because we cast raw page
  bytes to structs).
- **ThreadSanitizer (TSan)** records which thread touched which memory and reports *data races*:
  two threads accessing the same memory, at least one writing, without synchronisation. Useless
  today (single-threaded), essential from M3.

`if(ENABLE_SANITIZERS AND ENABLE_TSAN) message(FATAL_ERROR ...)`: ASan and TSan both replace the
memory allocator and both reserve huge regions of virtual address space ("shadow memory"), so they
cannot be in one binary. This line gives a clear error instead of a confusing link failure.

`-fno-sanitize-recover=all`: by default UBSan prints a warning and *keeps going*, so the test still
passes and CI stays green. This flag makes it abort, so the test fails. **Remove it** and UB bugs
would be printed in logs nobody reads.

`-fno-omit-frame-pointer`: keeps a register pointing at each function's stack frame, so sanitizer
stack traces are complete and readable.

`add_link_options(...)`: the sanitizer runtime library must also be linked in, not just compiled.

### GoogleTest
```cmake
find_package(GTest QUIET)
if(NOT GTest_FOUND)
    include(FetchContent)
    FetchContent_Declare(googletest GIT_REPOSITORY ... GIT_TAG v1.14.0)
    ...
```
- First try the copy installed on the machine (`apt install libgtest-dev`, which CI does): fast.
- Otherwise download a specific tagged version. **Pinned** to `v1.14.0` so a new GoogleTest release
  cannot suddenly break our build.
- `INSTALL_GTEST OFF`: we only use GoogleTest to build our tests; we do not want `make install` to
  install it on the system.
- `include(GoogleTest)` provides `gtest_discover_tests`, used in `engine/CMakeLists.txt`.

`MINIDB_BUILD_TESTS` and `MINIDB_BUILD_BENCH` let the Docker image (M10) skip tests and benchmarks
for a smaller, faster build, and let sanitizer builds skip benchmarks.

### Sub-directories
`add_subdirectory(engine)` runs `engine/CMakeLists.txt`. `bench` is added only if benchmarks are on.

## How to check it works
```bash
cmake -B build -G Ninja && cmake --build build && ctest --test-dir build      # 103 tests
cmake -B build-asan -G Ninja -DCMAKE_BUILD_TYPE=Debug -DENABLE_SANITIZERS=ON -DMINIDB_BUILD_BENCH=OFF
cmake -B x -DENABLE_SANITIZERS=ON -DENABLE_TSAN=ON     # must fail with our FATAL_ERROR message
```

## M3 change
`find_package(Threads REQUIRED)`: provides the `Threads::Threads` target used by tests, tools and benchmarks.
## M7 changes
`option(MINIDB_BUILD_SERVER ... ON)` and `add_subdirectory(server)`. The option exists because the server
downloads cpp-httplib at configure time: someone building only the engine offline can turn it off.
