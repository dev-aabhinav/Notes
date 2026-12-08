# Walkthrough: `engine/include/minidb/page_header.h` (M2)

## What it is for

**Analogy.** Every box in the basement now has a sticker on its lid: "this box contains every change up to
line 1,234 of the register". After a fire, the librarian replaying the register can skip any line whose
number is not bigger than the sticker: that change is already in the box.

**Technically.** The first 8 bytes of *every* page hold `page_lsn`, the LSN of the newest log record whose
change the page contains. Two users:
- **Redo** (recovery): re-apply a record only if `page_lsn < record.lsn`. This makes redo *idempotent*
  (running it twice, e.g. after a crash during recovery, changes nothing the second time).
- **The WAL rule** (buffer pool): before writing a dirty page, flush the log up to `page_lsn`.

```mermaid
flowchart LR
    P["any 4 KB page"] --> H["bytes 0-7: page_lsn"]
    P --> R["bytes 8-4095: node / bucket / directory / header contents"]
```

## Line by line

```cpp
struct PageHeader { lsn_t page_lsn; };
static_assert(sizeof(PageHeader) == 8, ...);
static_assert(std::is_standard_layout_v<PageHeader> && std::is_trivially_copyable_v<PageHeader>);
constexpr std::size_t kPageHeaderSize = sizeof(PageHeader);
```
Every page struct (`LeafNode`, `InternalNode`, `TreeHeaderPage`, `HashBucketPage`, `HashDirectoryPage`,
`HashMetaPage`) now starts with a `PageHeader page;` member, so the LSN is always at offset 0.

```cpp
inline lsn_t GetPageLsn(const char* page_data) { lsn_t lsn; std::memcpy(&lsn, page_data, sizeof(lsn)); return lsn; }
inline void SetPageLsn(char* page_data, lsn_t lsn) { std::memcpy(page_data, &lsn, sizeof(lsn)); }
```
Code that does not know the page type (buffer pool, recovery) reads and writes the LSN through these.
**Why `std::memcpy` and not `*reinterpret_cast<lsn_t*>(page_data)`?** Reading a typed value out of a
`char` buffer through a cast is, strictly, undefined behaviour in C++ (strict aliasing, and the address
may not be aligned). `memcpy` of 8 bytes is always defined, and compilers turn it into one load instruction.

## What would break without it
- Without the LSN, redo cannot tell whether a page already has a change. Re-applying a byte range is
  harmless only if nothing newer was applied on top; with logical undo (CLRs) in the mix, blind redo can
  resurrect undone data.
- Without the WAL rule using it, a page could reach disk before its log record: after a crash, an
  uncommitted change would be on disk with no record to undo it.

## Cost
8 bytes per page: leaf capacity 255 -> 254, internal 340 -> 339, hash directory 1024 -> 512 entries
(ADR 0018).
