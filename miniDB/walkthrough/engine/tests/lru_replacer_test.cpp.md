# Walkthrough: `engine/tests/lru_replacer_test.cpp`

Tests `LRUReplacer` in isolation (no buffer pool, no files). See `lru_replacer.cpp.md` for the
per-test table of what each case proves; summary here.

## Structure
1. **Hand-written scenarios** for every branch of `LinkAtHead`/`Unlink`: empty list, unpin order,
   pin from the middle, pin the head and the tail, everything pinned, pin of an absent frame, double
   unpin, re-unpin after pin, out-of-range ids.
2. **Brute-force comparison** (`MatchesBruteForceOnRandomOps`): 200,000 random Unpin/Pin/Victim on 64
   frames against a `std::list<frame_id_t>` (front = least recent). After **every** operation `Size()`
   must match too, so a bookkeeping bug is caught at the exact operation that causes it.

```cpp
case 2: {   // Victim
    std::optional<frame_id_t> expected;
    if (!brute.empty()) { expected = brute.front(); brute.pop_front(); }
    ASSERT_EQ(fast.Victim(), expected) << "op " << i;
    break;
}
```
**C++ detail:** the braces around `case 2:` create a scope; without them, declaring `expected` inside a
`switch` case and jumping past it to another label is a compile error ("jump to case label crosses
initialization").

`std::optional` compares naturally: `nullopt == nullopt`, and two engaged optionals compare their values.

## Edge cases worth remembering for interviews
- Pin of a frame that is not in the list must be a no-op (the pool pins on every hit).
- Unpin of a frame already in the list must not move it (no fake recency).
