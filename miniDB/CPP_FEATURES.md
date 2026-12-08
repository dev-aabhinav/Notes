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

Coming in later milestones: `std::mutex`, `std::shared_mutex`, `std::lock_guard`/`unique_lock`,
`std::atomic`, `std::condition_variable` (M3); `std::variant` and visitors for the SQL AST (M6).
