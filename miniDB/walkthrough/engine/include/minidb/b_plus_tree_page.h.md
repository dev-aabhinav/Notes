# Walkthrough: `engine/include/minidb/b_plus_tree_page.h`

## What it is for

**Analogy.** The catalog is made of index cards, each one page big. Two kinds: **signpost cards**
(internal nodes: "keys below 50 -> drawer A, 50 to 70 -> drawer B, ...") and **entry cards** (leaves:
the actual "key -> value" lines, sorted, each card pointing to the next card on its right).

**Technically.** The exact byte layout of B+ tree nodes inside a 4096-byte page, as C++ structs that are
read directly from page memory (no serialisation step).

```mermaid
flowchart TD
    R["Internal (root): c0 | 50 | c1 | 70 | c2"]
    R --> L1["Leaf: 10 20 30 40"]
    R --> L2["Leaf: 50 60"]
    R --> L3["Leaf: 70 80 90"]
    L1 -->|next_leaf| L2 -->|next_leaf| L3
```

## Line by line

```cpp
using KeyType = std::int64_t;
using ValueType = std::int64_t;
```
Fixed 8-byte keys and values. Simple, and fixed size makes capacity a compile-time constant.
In M5 the value becomes a **RID** (record id: page id + slot) pointing into a table, and secondary
indexes on table columns use these same int64 keys.

```cpp
enum class NodeType : std::int32_t { kInvalid = 0, kLeaf = 1, kInternal = 2 };
```
**C++ feature: enum with a fixed underlying type** (`: std::int32_t`). The enum is stored on disk, so its
size must be exactly 4 bytes on every compiler. `kInvalid = 0` is deliberate: a freshly zeroed page
(from `NewPage` or reading past EOF) reads as "invalid", never accidentally as a leaf.

> **M2:** every node now starts with an 8-byte `PageHeader` (the page LSN) *before* the `NodeHeader`, so
> the arrays start at byte 24 and capacities are 254 (leaf) and 339 (internal). The numbers below that
> say 255 / 340 describe M1; see "M2 changes" at the end.

```cpp
struct NodeHeader {
    NodeType type;
    std::int32_t size;       // leaf: number of keys; internal: number of children
    page_id_t next_leaf;     // leaf only: right sibling, kInvalidPageId at the end
    std::int32_t reserved;   // padding, keeps the arrays 8-byte aligned
};
static_assert(sizeof(NodeHeader) == 16, "header must be 16 bytes");
```
- 4 x 4 bytes = 16. The `reserved` field makes the padding explicit: without it, the compiler would
  insert 4 hidden padding bytes before the `int64` key array anyway (to align it to 8). Explicit padding
  means the on-disk layout is spelled out, not left to the compiler.
- **C++ feature: `static_assert`**: a compile-time check. If someone adds a field, the build fails
  instead of silently changing the disk format.
- Note `size` means different things in leaves (keys) and internal nodes (children). Easy to trip over.

```cpp
constexpr int kLeafCapacity =
    static_cast<int>((kPageSize - sizeof(NodeHeader)) / (sizeof(KeyType) + sizeof(ValueType)));
// 16 + N * (8 + 8) <= 4096  ->  N = 255
constexpr int kInternalCapacity =
    static_cast<int>((kPageSize - sizeof(NodeHeader)) / (sizeof(KeyType) + sizeof(page_id_t)));
// 16 + N * 8 + N * 4 <= 4096  ->  N = 340
```
Capacity is *computed* from the page size. **Fan-out 340** is why B+ trees are shallow: 340^2 = 115,600
and 340^3 = 39 million. Measured: a 1M-key tree built in random order has **height 3**, 5,700 leaves,
31 internal nodes, average leaf fill 0.688 (`bench/results/range_scan_2026-11-18.md`).

### LeafNode
```cpp
struct LeafNode {
    NodeHeader header;
    KeyType keys[kLeafCapacity];
    ValueType values[kLeafCapacity];
```
**Two separate arrays, not an array of (key, value) pairs.** Binary search touches only keys; with
separate arrays the 255 keys sit in 2,040 contiguous bytes (32 cache lines), and values are read only
for the one match. Interleaved pairs would pull values into cache for nothing.

```cpp
    void Init() { header.type = NodeType::kLeaf; header.size = 0; header.next_leaf = kInvalidPageId; header.reserved = 0; }
    int Size() const { return header.size; }
    int LowerBound(KeyType key) const {
        return static_cast<int>(std::lower_bound(keys, keys + header.size, key) - keys);
    }
```
- No constructor: the struct must stay *trivial* so it can live inside raw page bytes. `Init()` is called
  explicitly on a fresh page.
- **`std::lower_bound`** (from `<algorithm>`): binary search returning the first position whose key is
  `>= key`. That is both "where the key is" and "where it would be inserted". Pointer subtraction
  (`... - keys`) turns the returned pointer into an index.

```cpp
    std::optional<ValueType> Lookup(KeyType key) const {
        int i = LowerBound(key);
        if (i < header.size && keys[i] == key) return values[i];
        return std::nullopt;
    }
```
`i < header.size` check first: if the key is larger than every key, `i == size` and `keys[i]` is past
the end (stale data from an older use of the page). Swap the two conditions and lookups could return
garbage.

### InternalNode
```cpp
// keys[0] is unused. children[i] holds keys in [keys[i], keys[i+1]).
//   children:   c0     c1      c2      c3
//   keys:          k1      k2      k3
//   c0 < k1 <= c1 < k2 <= c2 < k3 <= c3
struct InternalNode {
    NodeHeader header;
    KeyType keys[kInternalCapacity];
    page_id_t children[kInternalCapacity];
```
n children need n-1 separators. Keeping `keys[0]` unused makes `keys[i]` line up with `children[i]`
("the smallest key that can be in child i"), which simplifies every shift in insert and delete. Costs
8 bytes per node.

```cpp
    int ChildIndex(KeyType key) const {
        const KeyType* first = keys + 1;
        const KeyType* last = keys + header.size;
        return static_cast<int>(std::upper_bound(first, last, key) - keys) - 1;
    }
```
`upper_bound` = first separator `> key`. The child to follow is the one just before it. Result:
the last `i` with `keys[i] <= key`, or 0 if `key` is below every separator.
**Key equal to a separator goes RIGHT** (into `children[i]`, where `keys[i] == key`). This must match how
splits create separators: the separator is the first key of the *right* node (copy up). Using
`lower_bound` here instead would send equal keys left, where they are not, and `Find` would miss
exactly the keys that equal separators. Test `InternalChildIndexBoundaries` pins this down.

### TreeHeaderPage
```cpp
struct TreeHeaderPage { page_id_t root_page_id; std::int32_t leaf_max_size; std::int32_t internal_max_size; };
```
One per tree, at a fixed page id that the owner remembers. Why not just remember the root id in memory?
The root **moves** when the tree grows or shrinks; the header page is the stable entry point, and it
persists across restarts. Storing the size limits means a reopened tree keeps splitting the same way
(tests use tiny limits like 3 to force deep trees).

### Static checks and GetNodeType
```cpp
static_assert(sizeof(LeafNode) <= kPageSize, ...);
static_assert(std::is_standard_layout_v<LeafNode> && std::is_trivially_copyable_v<LeafNode>);
inline NodeType GetNodeType(const char* page_data) { return reinterpret_cast<const NodeHeader*>(page_data)->type; }
```
- **C++ feature: type traits** (`std::is_standard_layout_v<T>`): compile-time questions about a type.
  These guarantee the struct can be safely viewed as raw bytes (see `page_guard.h.md`).
- `GetNodeType` works because *both* node structs start with `NodeHeader`: you can read the type before
  knowing which struct the page is. (Standard-layout guarantees the first member is at offset 0.)

## Tests
`BPlusTreeNodeTest.CapacitiesMatchTheMath` (255 / 340 / both exactly 4096 bytes),
`LeafLowerBoundAndLookup` (before, equal, between, past the end), `InternalChildIndexBoundaries`
(below all, equal goes right, above all).

## M2 changes: the page LSN comes first

```cpp
struct LeafNode     { PageHeader page; NodeHeader header; KeyType keys[254]; ValueType values[254]; };   // 4088 B
struct InternalNode { PageHeader page; NodeHeader header; KeyType keys[339]; page_id_t children[339]; }; // 4092 B data
struct TreeHeaderPage { PageHeader page; page_id_t root_page_id; std::int32_t leaf_max_size; std::int32_t internal_max_size; };
constexpr std::size_t kNodePrefixSize = kPageHeaderSize + sizeof(NodeHeader);   // 24
```
- Capacities are still *computed*: `(4096 - 24) / 16 = 254` and `(4096 - 24) / 12 = 339`.
- **`sizeof(InternalNode)` is 4096, not 4092.** A struct's size is rounded up to a multiple of its
  strictest member alignment (8, because of the `int64` keys) so that arrays of it stay aligned. The 4
  padding bytes are invisible but real. The capacity test first expected 4092 and failed, which is how this
  was noticed; the test now asserts 4096 with this explanation in a comment.
- `GetNodeType` now reads at `page_data + kPageHeaderSize`.
- New `static_assert(offsetof(LeafNode, header) == kPageHeaderSize)` (and for internal nodes).
  **C++ feature: `offsetof(Struct, member)`**: the byte offset of a member, at compile time; valid for
  standard-layout types. It pins the on-disk layout: if someone reorders members, the build fails.
## M5: keys are byte strings

**Library analogy.** The drawer used to hold only number cards. Now each drawer is made for cards of
one fixed width (say 24 letters), and cards are filed by comparing letters left to right.

- `NodeHeader.reserved` became `key_size`; `TreeHeaderPage` gained `key_size`.
- The node structs hold ONLY the headers; the arrays that follow in the page are reached through
  accessors (`KeyAt`, `ValueAt`, `ChildAt`, `SetKeyAt`, ...), because their sizes depend on the key size:
  leaf capacity `(4096 - 24) / (key_size + 8)`, internal `(4096 - 24) / (key_size + 4)`.
  8-byte keys: 254 and 339, exactly as before; 256-byte keys: 15 and 15.
- `CompareKeys` = `memcmp`. `LowerBound` / `ChildIndex` are hand-written binary searches over it.
- `InsertAt` / `RemoveAt` shift entries with `memmove` (source and destination overlap; `memcpy` would be undefined).
- `EncodeInt64Key` / `DecodeInt64Key`: big-endian with the sign bit flipped, so memcmp order is numeric order.
- Values and children are read with `memcpy`: after a key array of, say, 13-byte keys they are not 8-byte aligned.

```mermaid
flowchart LR
    A["prefix 24 B"] --> K["keys: capacity x key_size"] --> V["values: capacity x 8 (leaf)<br/>children: capacity x 4 (internal)"]
```

**C++ notes.** `reinterpret_cast<char*>(this) + kNodePrefixSize`: the struct is laid over a whole 4 KB
page buffer, so the bytes after it belong to the same buffer (the test builds nodes in an `alignas(8)`
page-sized buffer for the same reason; a `LeafNode` on the stack would now overflow).
What breaks if removed: `CheckKeySize` (in the tree) - a 7-byte key in an 8-byte tree would make memcmp
read one byte past the caller's string.
