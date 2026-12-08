# Walkthrough: `engine/include/minidb/hash_table_page.h`

## What it is for
The hash function and the three page layouts of the extendible hash table.

**Analogy.** A coat check with numbered bins. You compute a number from the ticket (hash), look at its
last few binary digits, and a **directory** board tells you which bin holds those digits. When a bin
overflows it is split in two by looking at one more digit; if the board cannot tell the two halves
apart yet, the board is doubled first.

```mermaid
flowchart LR
    K[key] -->|HashKey| H["64-bit hash"] -->|"low global_depth bits"| D["directory entry i"]
    D --> B["bucket page (local_depth, up to 255 pairs)"]
    M["meta page: global_depth, dir page ids"] -.-> D
```

## Line by line

```cpp
inline std::uint64_t HashKey(KeyType key) {
    std::uint64_t x = static_cast<std::uint64_t>(key);
    x ^= x >> 30; x *= 0xbf58476d1ce4e5b9ULL;
    x ^= x >> 27; x *= 0x94d049bb133111ebULL;
    x ^= x >> 31;
    return x;
}
```
The **splitmix64 finaliser**: xor-shifts and multiplications by large odd constants so that every input
bit affects every output bit ("avalanche"). We only use the **low** bits of the hash, so they must be
well mixed.
- Converting to unsigned first: right-shifting a negative signed number is implementation-defined, and
  signed overflow in the multiply would be undefined behaviour. Unsigned arithmetic wraps by definition.
- **Why not `std::hash<int64_t>`?** In libstdc++ it is the identity function. Keys 0, 1024, 2048, ...
  share their low 10 bits, so with an identity hash they all land in the same bucket until the directory
  reaches depth 11+. Test `IdentityHashBlowsUpDirectoryOnPatternedKeys` measures it (identity reaches
  depth >= 13 for 2,000 such keys; the mixing hash stays <= 5).

```cpp
inline std::uint64_t IdentityHash(KeyType key) { return static_cast<std::uint64_t>(key); }
using HashFunction = std::uint64_t (*)(KeyType);
```
- Identity exists only so whiteboard tests can predict exactly where keys go (4 = 100, 5 = 101, ...).
- **C++ feature: function pointer type.** `HashFunction` is "pointer to a function taking `KeyType` and
  returning `uint64_t`". The table stores one, so tests can swap the hash.

```cpp
constexpr int kBucketCapacity = static_cast<int>(
    (kPageSize - 2 * sizeof(std::int32_t)) / (sizeof(KeyType) + sizeof(ValueType)));   // 255
struct HashBucketPage {
    std::int32_t local_depth;
    std::int32_t size;
    KeyType keys[kBucketCapacity];
    ValueType values[kBucketCapacity];
    void Init(int depth) { local_depth = depth; size = 0; }
    int IndexOf(KeyType key) const { for (i < size) if (keys[i] == key) return i; return -1; }
};
```
- 8 + 255 x 16 = 4088 bytes (8 spare).
- **local_depth**: how many low hash bits all keys in this bucket share.
- **Unsorted, linear scan.** Keeping it sorted would make inserts shift data; a scan of up to 255
  contiguous int64s is a few hundred nanoseconds and very cache/prefetch friendly. A miss must scan the
  whole bucket, which is why misses are slower than hits in the benchmark (372 ns vs 324 ns per lookup,
  `bench/results/lookup_2026-11-22.md`).

```cpp
constexpr int kDirEntriesPerPage = static_cast<int>(kPageSize / sizeof(page_id_t));   // 1024
struct HashDirectoryPage { page_id_t buckets[kDirEntriesPerPage]; };
```
The directory is an array of 2^global_depth bucket page ids, split across pages of 1024 entries.

```cpp
constexpr int kMaxDirPages = static_cast<int>((kPageSize - 4 * sizeof(std::int32_t)) / sizeof(page_id_t));  // 1020
constexpr int kMaxGlobalDepth = 19;
struct HashMetaPage {
    std::int32_t global_depth; std::int32_t bucket_max_size; std::int32_t num_dir_pages; std::int32_t reserved;
    page_id_t dir_pages[kMaxDirPages];
};
```
The meta page lists the directory pages. 1020 slots fit; 2^19 entries / 1024 = 512 pages fit, 2^20 would
need 1024 > 1020. So **19 is the hard maximum depth**, enforced by `static_assert`s so the numbers cannot
drift apart. Beyond it, `Insert` throws `HashTableFullError`.

## Static asserts
Sizes fit in a page; bucket capacity is exactly 255; directory page is exactly 4096 bytes; structs are
standard-layout and trivially copyable (safe to view raw page bytes as them).

## M2 changes

Every hash page starts with `PageHeader page;` (8 bytes):

| | M1 | M2 |
|---|---|---|
| Bucket | `local_depth, size, keys[255], values[255]` (4088 B) | `page_lsn, local_depth, size, keys[255], values[255]` (4096 B: the 8 spare bytes are used) |
| Directory page | `buckets[1024]` | `page_lsn, buckets[512]` |
| Meta page | `..., dir_pages[1020]` | `page_lsn, ..., dir_pages[1018]` |
| Max global depth | 19 | 18 |

**Why 512 and not 1022 directory entries per page?** `DoubleDirectory` copies whole directory pages
(new page k + old_pages = copy of page k). That is correct only if every directory size 2^g that spans
several pages is a multiple of the entries per page, i.e. entries per page must be a **power of two**.
1022 is not; 512 is (half of each directory page is unused). A `static_assert` checks the power of two:
`(x & (x - 1)) == 0` is true exactly for powers of two (a power of two has a single 1 bit).

Max depth: 2^18 entries / 512 = 512 directory pages fit in the meta page's 1018 slots; 2^19 would need 1024.

The hash table does **not** log its changes (it is not used by the SQL layer): it keeps calling
`MarkDirty`, which throws if a log manager is attached. Making it crash-safe would follow the B+ tree's
pattern (BeginWrite + an OP_END per operation).