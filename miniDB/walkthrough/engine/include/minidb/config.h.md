# Walkthrough: `engine/include/minidb/config.h`

**Read this first.** Every other engine file includes it.

## What it is for

**Library analogy.** Before anyone builds shelves, the library agrees on one box size and one way of
numbering shelves. `config.h` is that agreement: a box (page) is 4096 bytes, shelf numbers (page ids)
are 32-bit integers, and "-1" means "no shelf".

**Technically.** It defines the engine's basic units: `kPageSize`, `page_id_t`, `frame_id_t` and their
invalid sentinels. Changing one number here changes the layout of every on-disk structure.

```mermaid
flowchart LR
    C[config.h] --> P[page.h] & D[disk_manager.h] & R[replacer.h] & BP[b_plus_tree_page.h] & H[hash_table_page.h]
```

## Line by line

```cpp
#pragma once
```
**C++ feature: include guard.** `#include` literally pastes a file's text. If two headers both include
`config.h`, it would be pasted twice and the compiler would complain "redefinition". `#pragma once`
tells the compiler "paste this file at most once per .cpp". Supported by every mainstream compiler.
The portable alternative is `#ifndef CONFIG_H / #define CONFIG_H / ... / #endif`.

```cpp
#include <cstddef>   // std::size_t
#include <cstdint>   // std::int32_t
```
`<cstdint>` gives integer types with a **guaranteed width**. Plain `int` is "at least 16 bits";
on-disk formats need exact sizes, so we use `std::int32_t` (exactly 32 bits).
`std::size_t` is the unsigned type used for sizes and array indices (64-bit on our machines).

```cpp
namespace minidb {
```
**C++ feature: namespace.** Everything inside is really called `minidb::kPageSize`, etc. Prevents name
clashes with other libraries (another library might also define `Page`).

```cpp
constexpr std::size_t kPageSize = 4096;
```
**C++ feature: `constexpr`.** A constant whose value is known at compile time. It can size arrays
(`char buf[kPageSize]`) and be used in `static_assert`. Unlike `#define PAGE_SIZE 4096`, it has a type
and respects namespaces.

Why **4096**?
- It is the OS's virtual-memory page size on x86-64 and most ARM machines, and a multiple of an SSD's
  and a disk's sector size. A 4 KB read is one natural unit of I/O for the hardware and the kernel.
- Postgres uses 8 KB pages, InnoDB 16 KB, SQLite 4 KB by default. Bigger pages mean more keys per B+ tree
  node (shorter trees), but more wasted I/O when you only need one row.

**What breaks if you change it?** Every node capacity (`kLeafCapacity` = 255) is computed from it, so
B+ tree and hash layouts change; existing `.db` files become unreadable. The tests that assert
`kLeafCapacity == 255` would fail, on purpose.

```cpp
using page_id_t = std::int32_t;
constexpr page_id_t kInvalidPageId = -1;
```
**C++ feature: `using` type alias.** `page_id_t` is just another name for `int32_t`. Why bother?
Readability (`page_id_t child` says what it is) and one place to change if we ever need 64-bit ids.

Signed 32-bit gives 2^31 pages x 4 KB = **8 TB** maximum file size, plenty here. Signed (not unsigned)
so that `-1` can be the "no page" sentinel, e.g. "this leaf has no right neighbour" or "the tree has
no root yet".

```cpp
using frame_id_t = std::int32_t;
constexpr frame_id_t kInvalidFrameId = -1;
```
A **frame** is a slot in memory; a **page** is a block on disk. The same page can sit in different
frames at different times. Giving them different type names documents which one a variable means,
even though both are `int32_t` (the compiler would not stop you mixing them: a type alias is not a new
type. A stricter design would wrap each in a tiny struct).

## Edge cases and tests
- `BPlusTreeNodeTest.CapacitiesMatchTheMath` checks the capacities derived from `kPageSize`.
- `DiskManagerTest.InvalidPageIdThrows` checks that `-1` is rejected as a page id.

## Interview angle
"Why 4 KB pages?" Matches the OS page and SSD write unit, so one page read is one natural I/O; bigger
pages give higher fan-out at the cost of read amplification for point lookups.

## M2 additions

```cpp
using lsn_t = std::uint64_t;
constexpr lsn_t kInvalidLsn = 0;
using txn_id_t = std::uint64_t;
constexpr txn_id_t kInvalidTxnId = 0;
```
- **LSN = byte offset of a log record in the log file.** 64-bit, unsigned (offsets are never negative).
  0 is never a real record because the log file starts with a 16-byte header, so 0 can mean "no record":
  the LSN of a page no logged change has touched, or "nothing to undo" at the end of a chain.
- Transaction id 0 = "no transaction" (e.g. checkpoint records).