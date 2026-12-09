# Walkthrough: `engine/include/minidb/extendible_hash_table.h`

## What it is for
Public interface of the disk-backed **extendible hash table** (`int64 -> int64`, unique keys).
Implementation: `extendible_hash_table.cpp.md`. Layouts and hash: `hash_table_page.h.md`.

**Why extendible hashing?** Point lookups in exactly 2 page reads (1 directory page + 1 bucket) no matter
how big the table gets, and it grows **one bucket at a time** (no "rehash everything" pause like a
classic hash table). The price: no ordering, so no range scans; that is what the B+ tree is for.

## Key members

```cpp
class HashTableFullError : public std::runtime_error { using std::runtime_error::runtime_error; };
struct HashTableStats { int global_depth; std::int64_t directory_size, num_buckets, num_keys, directory_pages;
                        double avg_bucket_fill; std::vector<std::int64_t> buckets_by_local_depth; };
```

```cpp
    explicit ExtendibleHashTable(BufferPoolManager* bpm, page_id_t meta_page_id = kInvalidPageId,
                                 int bucket_max_size = kBucketCapacity, HashFunction hash = HashKey);
```
Create or open, like the B+ tree. **The same hash function must be used every time** a table is opened:
the hash is not stored on disk (you cannot store a function pointer on disk; its address changes every
run). Opening with a different hash would look keys up in the wrong buckets.

```cpp
    std::optional<ValueType> Find(KeyType key) const;
    bool Insert(KeyType key, ValueType value);   // throws HashTableFullError past depth 19
    bool Remove(KeyType key);                    // buckets never merge
    int GlobalDepth() const; std::int64_t DirectorySize() const { return std::int64_t{1} << global_depth_; }
    HashTableStats Stats() const;
    std::int64_t NumSplits() const; std::int64_t NumDoublings() const;
    page_id_t BucketAt(std::int64_t index) const;
```
`std::int64_t{1} << global_depth_`: write the 1 as 64-bit before shifting; `1 << 40` on a plain `int`
would be undefined behaviour (only matters if the max depth were raised past 30).

```cpp
private:
    std::int64_t DirIndex(KeyType key) const;
    void SetBucketAt(std::int64_t index, page_id_t bucket);
    void DoubleDirectory();
    void SplitBucket(std::int64_t index);
    void SaveMeta();
    BufferPoolManager* bpm_; page_id_t meta_page_id_; HashFunction hash_;
    int bucket_max_size_; int global_depth_ = 0;
    std::vector<page_id_t> dir_pages_;   // cached copy of the meta page
    std::int64_t num_splits_ = 0; std::int64_t num_doublings_ = 0;
```
- **Cached meta page**: global depth and directory page ids live in memory, so `Find` does not fetch
  the meta page (2 page accesses per lookup, not 3). Every change is written through with `SaveMeta()`.
- Split/doubling counters are in memory only (they reset on reopen); they exist for `bench/hash_growth.cpp`.
- **Never merges or shrinks**: after mass deletes, buckets stay allocated. A known simplification.

## M3 changes: thread safety (ADR 0023)
- `mutable std::shared_mutex dir_latch_` guards `global_depth_` and `dir_pages_`: shared for
  Find/Insert/Remove, exclusive for split and doubling.
- `*Locked` helpers (`BucketAtLocked`, `DirectorySizeLocked`) assume the latch is held. They exist because a
  `std::shared_mutex` must not be locked twice by the same thread (undefined behaviour / self-deadlock):
  internal code calls the `Locked` versions, public ones lock and delegate.
- Split counters are atomics.