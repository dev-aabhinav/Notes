# Walkthrough: `engine/include/minidb/lock_types.h` (M4)

## What it is for
The vocabulary of locking: lock modes, what can be locked, isolation levels.

**Analogy.** Reserving books in the library. "I am reading this book" (S) can be shared; "I am rewriting
this book" (X) cannot be shared with anyone. Before reserving one book you put a note on the shelf: "someone
is reading in here" (IS) or "someone is rewriting in here" (IX). A person who wants to inventory the whole
shelf (S on the shelf) sees the IX note and waits; two rewriters of different books on the same shelf (IX +
IX) do not bother each other.

## Lock modes and the matrix
```cpp
enum class LockMode : std::uint8_t { kIntentionShared, kIntentionExclusive, kShared, kExclusive };
bool LocksCompatible(LockMode a, LockMode b);
```
|      | IS | IX | S | X |
|---|---|---|---|---|
| IS | yes | yes | yes | no |
| IX | yes | yes | no | no |
| S  | yes | no  | yes | no |
| X  | no  | no  | no | no |

Read it as: can a lock in the row's mode be granted while another transaction holds the column's mode?
- IX + IX: two writers in the same tree, on different keys: fine (their key X locks sort out the rest).
- S + IX: a scan (S on the whole tree) and a writer (IX on the tree): never together. That is the phantom
  protection.

```cpp
bool LockCovers(LockMode held, LockMode requested);   // X covers all; S covers S, IS; IX covers IX, IS
LockMode LockJoin(LockMode a, LockMode b);            // weakest mode covering both; S + IX -> X
```
Used for re-requests and upgrades. Real systems have SIX (S + IX: "I scan everything and update some");
miniDB joins to X: stricter (blocks other readers too), still correct, one mode fewer to explain.

## ResourceId
```cpp
struct ResourceId { enum class Kind { kTree, kKey }; Kind kind; page_id_t tree; std::int64_t key; ... };
struct ResourceIdHash { std::size_t operator()(const ResourceId&) const; };
```
- A tree is named by its header page id (stable for the tree's lifetime).
- **Key VALUES, not records:** `ResourceId::Key(tree, 7)` can be locked whether or not key 7 exists, so a
  serializable read of a missing key prevents its insertion (no point phantom).
- **C++ feature: custom hash functor + `operator==`** make `ResourceId` usable as an `unordered_map` key.
  The combine formula (`h ^= x + 0x9e3779b9... + (h << 6) + (h >> 2)`) is the classic boost::hash_combine:
  the constant is the golden ratio in fixed point; the shifts spread bits so `(tree 1, key 2)` and
  `(tree 2, key 1)` do not collide.

## IsolationLevel
`kReadUncommitted`, `kReadCommitted`, `kSerializable`: what each does is the table in
`transactional_tree.h.md`; tests in `isolation_test.cpp.md` demonstrate each anomaly.

## M5
`ResourceId::Table(first_page)` and `ResourceId::Row(first_page, packed_rid)` reuse the two existing
kinds (an object and a value inside it). Page ids are unique, so a table and a tree never share a name.
Unique key values are locked as `Key(index tree header, hash of the key bytes)`.
