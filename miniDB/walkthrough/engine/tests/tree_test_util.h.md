# Walkthrough: `engine/tests/tree_test_util.h`

Shared by the insert and delete tests. Three things: the value convention, a full **invariant checker**,
and small node readers for whiteboard-shape tests.

## Value convention
```cpp
inline ValueType ValueFor(KeyType key) { return key * 10 + 7; }
```
Every key k is stored with value `10k + 7`. The checker can then verify every value without a side
table, and a value that ended up under the wrong key is detected.

## TreeChecker
```cpp
std::int64_t Check();   // returns the number of keys; fails the test on any violation
```
Recursive walk `CheckNode(pid, low, high, depth, is_root)`: every key in this subtree must be in
`[low, high)`. For child i of an internal node the bounds narrow to `[keys[i], keys[i+1])` (first child
inherits `low`, last child inherits `high`).

It checks, for **every** node:
| Rule | Leaf | Internal |
|---|---|---|
| all leaves at the same depth | yes | |
| size <= max | yes | yes |
| non-root size >= ceil(max/2) | yes | yes |
| at least 1 key / 2 children | yes | yes |
| keys sorted, strictly increasing | yes | yes (separators) |
| keys within `[low, high)` from the parent | yes | yes |
| value == ValueFor(key) | yes | |

Then `CheckLeafChain()`: following `next_leaf` from the leftmost leaf must visit exactly the leaves the
tree walk found, in the same order, and end with `kInvalidPageId`.

Details worth knowing:
- `ASSERT_*` inside a helper function returns from **that helper** only (GoogleTest's ASSERT is a
  `return`), so the checker stops at the first violation in a node but the caller continues. Good enough
  here because the caller compares the returned count, which will also be wrong.
- Before recursing, the child ids and keys are **copied out** and the guard is released: recursion
  fetches other pages, and with a small pool, holding a pin per level could exhaust frames.

This checker is the reason the randomized tests are trustworthy: they verify structure, not just that
lookups return the right values. It will be reused in M2 (verify the tree after crash recovery) and
M3 (after concurrent operations).

## Node readers
`LeafKeys(bpm, pid)`, `SeparatorKeys(bpm, pid)` (keys 1..size-1), `ChildAt(bpm, pid, i)`: used to
assert exact shapes like `(40) [10 20 30] [40 50]`.

`namespace tree_test` keeps these names out of `minidb`; test files bring them in with
`using namespace tree_test;` (fine in a .cpp test file, avoided in real headers because it leaks
names into every includer).

## M5
Reads keys through `DecodeInt64Key(node->KeyAt(i))` and children through `ChildAt(i)`.
