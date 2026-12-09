# C++ features used in miniDB, and where each is first explained

Read the walkthroughs in the order of `README.md`; each feature is explained in full the first time it
appears (the file listed here) and only referred to afterwards.

| Feature | One-line meaning | First explained in |
|---|---|---|
| `#pragma once` | paste this header at most once per .cpp | `engine/include/minidb/config.h.md` |
| `<cstdint>` fixed-width ints | `int32_t` is exactly 32 bits (needed for on-disk formats) | `config.h.md` |
| namespace | names live under `minidb::` to avoid clashes | `config.h.md` |
| `constexpr` | compile-time constant with a type | `config.h.md` |
| `using` type alias | another name for an existing type | `config.h.md` |
| const member functions / const overloading | "does not modify the object"; read-only access path | `page.h.md` |
| `friend` | lets one other class touch private members | `page.h.md` |
| default member initializers | `int pin_count_ = 0;` | `page.h.md` |
| `explicit` constructor | no silent conversions | `disk_manager.h.md` |
| pass by `const&` | no copy, no modification | `disk_manager.h.md` |
| destructor and **RAII** | release resources automatically at end of scope | `disk_manager.h.md` |
| `= delete` copy operations, rule of three/five | forbid copies of resource owners | `disk_manager.h.md` |
| anonymous namespace | file-private helpers | `src/disk_manager.cpp.md` |
| `[[noreturn]]` | function never returns normally | `disk_manager.cpp.md` |
| exceptions and stack unwinding | `throw` runs destructors on the way out | `disk_manager.cpp.md` |
| `static_cast` | explicit, checked conversion | `disk_manager.cpp.md` |
| member initializer list | construct members directly | `disk_manager.cpp.md` |
| constructor that throws: no destructor call | clean up manually before throwing | `disk_manager.cpp.md` |
| virtual functions, virtual destructor | runtime polymorphism; safe delete through base pointer | `replacer.h.md` |
| pure virtual (`= 0`), abstract class | interface that must be implemented | `replacer.h.md` |
| `std::optional` (C++17) | a value or nothing | `replacer.h.md` |
| class templates | `LRUCache<K, V>` generated per type | `lru_cache.h.md` |
| `auto` | compiler deduces the type | `lru_cache.h.md` |
| `std::list::splice`, iterator stability | O(1) relink without invalidating iterators | `lru_cache.h.md` |
| `emplace_*` | construct in place | `lru_cache.h.md` |
| `typename` for dependent types | tell the compiler a template-dependent name is a type | `lru_cache.h.md` |
| `override` | compiler checks it really overrides | `lru_replacer.h.md` |
| `std::vector<bool>` pitfall | packed bits, proxy references | `lru_replacer.h.md` |
| default arguments | `LRUKReplacer(n, k = 2)` | `lru_k_replacer.h.md` |
| `std::pair` ordering, `std::set` (red-black tree) | sorted unique keys, O(log n) | `lru_k_replacer.h.md` |
| `std::deque` | O(1) push/pop at both ends | `lru_k_replacer.h.md` |
| inheriting constructors (`using Base::Base`) | reuse base constructors | `buffer_pool_manager.h.md` |
| `enum class` | scoped, no implicit int conversion | `buffer_pool_manager.h.md` |
| non-owning raw pointer, destruction order of locals | who deletes what, and when | `buffer_pool_manager.h.md` |
| `std::unique_ptr`, `std::make_unique` | single-owner smart pointer | `buffer_pool_manager.h.md` / `.cpp.md` |
| destructors are `noexcept` | never let an exception escape a destructor | `src/buffer_pool_manager.cpp.md` |
| references (`Page& old`) | alias, not a copy | `buffer_pool_manager.cpp.md` |
| `throw;` (rethrow) | pass the current exception on after cleanup | `buffer_pool_manager.cpp.md` |
| structured bindings (C++17) | `auto& [pid, f] : map` | `buffer_pool_manager.cpp.md` |
| move semantics, rvalue references, `std::move` | transfer ownership instead of copying | `page_guard.h.md` |
| `noexcept` moves | containers rely on it | `page_guard.h.md` |
| member function templates, `reinterpret_cast` | view raw bytes as a struct | `page_guard.h.md` |
| `inline` functions in headers | allowed to be defined in many .cpp files | `page_guard.h.md` |
| guaranteed copy elision (C++17) | returning move-only objects by value | `page_guard.h.md` |
| enum with fixed underlying type | exact size for on-disk enums | `b_plus_tree_page.h.md` |
| `static_assert` | compile-time check | `b_plus_tree_page.h.md` |
| type traits (`is_standard_layout_v`, `is_trivially_copyable_v`) | compile-time questions about types | `b_plus_tree_page.h.md` |
| `std::lower_bound` / `std::upper_bound` | binary search | `b_plus_tree_page.h.md` |
| `std::copy_backward` | safe right shift of overlapping ranges | `src/b_plus_tree.cpp.md` |
| `static` member function | no `this` | `b_plus_tree.h.md` |
| function pointer types | `std::uint64_t (*)(KeyType)` | `hash_table_page.h.md` |
| unsigned wrap-around vs signed overflow UB | why hashes use `uint64_t` | `hash_table_page.h.md` |
| block scope to end a guard early | `{ PageGuard g = ...; }` | `src/extendible_hash_table.cpp.md` |
| GoogleTest: `TEST`, `TEST_F`, fixtures, `EXPECT_` vs `ASSERT_` | the test framework | `engine/tests/disk_manager_test.cpp.md` |
| `switch` case scope braces | declaring variables inside a case | `engine/tests/lru_replacer_test.cpp.md` |
| `std::initializer_list` | `f({1, 2, 3})` | `engine/tests/lru_k_replacer_test.cpp.md` |
| lambdas, captures | inline anonymous functions | `bench/bench_lookup.cpp.md` |
| forwarding references (`Fn&&` in templates) | accept any callable | `bench/bench_util.h.md` |
| `std::optional::emplace` | construct the value later | `bench/hash_growth.cpp.md` |

## Added in M2

| Feature | One-line meaning | First explained in |
|---|---|---|
| `std::memcpy` to read typed values from bytes | the defined way around strict aliasing and misalignment | `engine/include/minidb/page_header.h.md` |
| `constexpr` functions, `inline constexpr` variables, `std::array` | values computed at compile time, shared by all .cpp files | `crc32.h.md` |
| `offsetof` | byte offset of a member, at compile time | `b_plus_tree_page.h.md` (M2 section) |
| struct tail padding | `sizeof` rounds up to the strictest alignment | `b_plus_tree_page.h.md` (M2 section) |
| power-of-two test `(x & (x - 1)) == 0` | single set bit | `hash_table_page.h.md` (M2 section) |
| `std::function` | holds any callable with a given signature | `log_manager.h.md` |
| `static constexpr` data members | class-level compile-time constants | `log_manager.h.md` |
| `std::unique_ptr<T[]>`, `std::make_unique<T[]>(n)` | owning pointer to an array (calls `delete[]`) | `engine/src/page_guard.cpp.md` |
| `std::priority_queue` | max-heap; `top()` is the largest | `engine/src/recovery_manager.cpp.md` |
| try / catch / rethrow to restore state | reset a flag even when an exception passes | `recovery_manager.cpp.md` |
| member destruction order | reverse of declaration; matters for dependencies | `database.h.md` |
| `fork`, `_exit`, `kill`, `waitpid` (POSIX) | real crashes in tests | `engine/tests/crash_workload.h.md` |
| `mmap(MAP_SHARED)` + `std::atomic` across processes | memory both parent and child see | `crash_workload.h.md` |
| placement new | construct an object in memory you already own | `crash_workload.h.md` |

## Added in M3

| Feature | One-line meaning | First explained in |
|---|---|---|
| `std::shared_mutex` | many readers OR one writer | `engine/include/minidb/page.h.md` (M3 section) |
| `std::lock_guard` | RAII lock, released at scope end | `buffer_pool_manager.h.md` (M3 section) |
| `std::atomic<T>`, `fetch_add`, `load`/`store` | indivisible, thread-visible reads and writes | `buffer_pool_manager.h.md`, `disk_manager.h.md` (M3) |
| non-recursive mutexes (self-deadlock) | locking a mutex you already hold waits forever | `log_manager.cpp.md`, `extendible_hash_table.h.md` (M3) |
| double-checked check with an atomic | cheap check without the lock, re-check with it | `log_manager.cpp.md` (M3) |
| `mutable` members | changeable from const methods (locks, counters) | `transaction_manager.h.md` (M3) |
| `std::unique_lock`, `std::shared_lock` | RAII exclusive / shared ownership of a mutex | `database.cpp.md`, `b_plus_tree.cpp.md` (M3) |
| function templates taking lambdas | the compiler generates one version per lambda type | `b_plus_tree.cpp.md` (M3, RunWrite) |
| `std::deque` reference stability | push_back never moves existing elements | `b_plus_tree.cpp.md` (M3, WriteContext) |
| `std::thread`, `join` | run a function on another thread; wait for it | `engine/tests/concurrency_test.cpp.md` |
| `std::memory_order_relaxed` | cheapest atomic ordering, for a lone flag | `bench/bench_concurrency.cpp.md` |
| `std::nth_element` | O(n) selection of the k-th smallest | `bench/bench_concurrency.cpp.md` |
| predefined sanitizer macros (`__SANITIZE_THREAD__`) | compile-time "am I under TSan/ASan?" | `crash_recovery_test.cpp.md` (M3) |

## Added in M4

| Feature | One-line meaning | First explained in |
|---|---|---|
| custom hash functor + `operator==` for `unordered_map` keys | use your own struct as a key | `engine/include/minidb/lock_types.h.md` |
| `static constexpr` local 2-D array | compile-time lookup table | `engine/src/lock_types.cpp.md` |
| `std::condition_variable`, `wait` in a `while` loop | sleep until notified; re-check (spurious wake-ups) | `lock_manager.h.md` |
| `wait_for` with a predicate | sleep at most a duration, or until a condition holds | `engine/src/lock_manager.cpp.md` |
| `std::list` iterator stability | iterators stay valid while other elements change | `lock_manager.h.md` |
| recursive lambda via `std::function` | a lambda that calls itself (DFS) | `lock_manager.cpp.md` |
| joining a `std::thread` in a destructor | an unjoined thread terminates the program | `lock_manager.cpp.md` |
| custom exception carrying data | `TransactionAbortedError::txn_id` | `lock_manager.h.md` |

## Added in M5

| Feature | One-line meaning | First explained in |
|---|---|---|
| `std::string_view` | a (pointer, length) view of characters, no copy | `b_plus_tree.h.md` (M5) |
| overload resolution: integral vs user-defined conversion | why `Find(5)` picks the int64 overload | `b_plus_tree.h.md` (M5) |
| `std::memmove` vs `std::memcpy` | memmove is defined for overlapping ranges | `b_plus_tree_page.h.md` (M5) |
| reading unaligned fields with `memcpy` | the defined way to read a u16/u64 at any address | `slotted_page.h.md` |
| struct laid over a page buffer, arrays past its end | `reinterpret_cast<char*>(this) + offset` | `b_plus_tree_page.h.md` (M5) |
| `alignas(8)` buffer | a stack buffer with a chosen alignment | `b_plus_tree_search_test.cpp.md` (M5) |
| named constructors (static factories) | `Column::Varchar("name", 32)` | `schema.h.md` |
| `std::optional<T>` as a return value | "maybe a row" without sentinels | `table_manager.h.md` |
| function-local `static const` | built once on first use, thread-safe since C++11 | `catalog.cpp.md` |
| function template taking any callable | `InTransaction(db, [&](Transaction*) {...})` | `catalog.cpp.md` |
| `std::istringstream` | read words from a string with `>>` | `schema.cpp.md` |
| lambda capturing `this` | a local helper using members | `slotted_page.cpp.md` |

## Added in M6

| Feature | One-line meaning | First explained in |
|---|---|---|
| `std::variant`, `std::holds_alternative`, `std::get` | a type-safe "one of these types" | `sql/ast.h.md` |
| trees of `std::unique_ptr` + a `Clone()` method | owned recursive structures, deep copy on demand | `sql/expression.h.md` |
| `__builtin_add_overflow` and friends | checked integer arithmetic (signed overflow is undefined) | `sql/expression.h.md` |
| `[[noreturn]]` | the function always throws (or exits) | `sql/parser.cpp.md` |
| non-virtual interface idiom | public non-virtual `Next` wraps private virtual `DoNext` | `sql/executor.h.md` |
| `dynamic_cast` on pointers | "is this executor a scan?" (nullptr if not) | `sql/executor.h.md` |
| `<cctype>` with `unsigned char` | `isalpha(c)` on a negative char is undefined behaviour | `sql/lexer.cpp.md` |
| small function templates for readability | `Is<SelectStmt>(stmt)` | `sql/session.cpp.md` |


## Added in M7

| Feature | One-line meaning | First explained in |
|---|---|---|
| `std::array` of `std::atomic`, value-initialized with `{}` | a fixed array of counters, all zero, never copied | `engine/include/minidb/events.h.md` |
| `std::vector<T> v = std::vector<T>(n)` vs `v{n}` | parentheses: n elements; braces: a list containing n | `events.h.md` |
| `std::chrono::system_clock` vs `steady_clock` | wall time (can jump) vs a clock for durations (never goes back) | `engine/src/events.cpp.md` |
| `thread_local` | one copy of the variable per thread | `engine/include/minidb/sql/deadline.h.md` |
| looping over a braced list of pointers | `for (std::string* t : {&a, &b, &c})` | `engine/src/sql/session.cpp.md` (M7) |
| `std::snprintf` | formatted output into a fixed buffer, never overflowing it | `server/src/json.cpp.md` |
| `std::shared_ptr` | shared ownership by reference count; freed by the last owner | `server/include/minidb_server/visitors.h.md` |
| `std::random_device` vs `std::mt19937` | OS randomness (for secrets) vs a fast, predictable generator (for reproducible data) | `server/src/visitors.cpp.md`, `server/src/seed.cpp.md` |
| `std::unique_lock` with `std::try_to_lock`, `owns_lock()` | try a mutex without waiting | `server/src/visitors.cpp.md` |
| forward declarations + `unique_ptr` to an incomplete type | keep a heavy header out of yours; define the destructor in the .cpp | `server/include/minidb_server/api.h.md` |
| `std::exception_ptr`, `std::rethrow_exception` | hold "some exception" and catch it by type later | `server/src/api.cpp.md` |
| lambda state shared across copies via `std::shared_ptr` | a callback that is copied must not keep separate counters | `server/src/api.cpp.md` |
| `fork` + `execv`, `pipe2`, `dup2`, `poll`, `prctl(PR_SET_PDEATHSIG)`, `getppid`, `sigprocmask` (POSIX/Linux) | start another program safely from a multithreaded process | `server/src/crash_lab.cpp.md` |
| `WIFEXITED` / `WEXITSTATUS` / `WIFSIGNALED` / `WTERMSIG` | how a child process ended | `server/src/crash_lab.cpp.md` |
| `O_CLOEXEC` | the descriptor is closed when the process execs another program | `server/src/crash_lab.cpp.md` |
| `pthread_sigmask` + `sigwait` | receive signals as an ordinary function return in one thread | `server/src/main.cpp.md` |
| `std::thread::detach` | let a thread run unjoined (only safe if nothing it uses is destroyed) | `server/src/crashlab_worker.cpp.md` |
| CMake `FetchContent`, `SYSTEM` includes, generator expressions | download a pinned dependency; no warnings from it; build-time paths | `server/CMakeLists.txt.md` |

The dashboard's TypeScript and React features are in `WEB_FEATURES.md` (M8).
