# Walkthrough: `engine/src/slotted_page.cpp` (M5)

Read `slotted_page.h.md` first.

- `Init`: type 3, no next page, no slots, `free_end = 4096`.
- Slot accessors use `std::memcpy` for the two u16 fields (no unaligned pointer casts).
- `FreeSpace`: `4096 - (24 + 4 * slots) - sum(used row lengths)`: what compaction could give.
- `Insert`: choose the first free slot (lambda `first_free_slot`), check the total, compact if the
  contiguous gap is too small, **choose the slot again** (compaction drops trailing free slots), then
  write `[0][row]` just below `free_end`.
- `Compact`: copies used rows into a temporary vector, trims trailing free slots, writes rows back
  from the end of the page, updates offsets, zeroes the gap (so a page's bytes depend only on its
  rows: smaller diffs in the log).
- `ReclaimTombstones(finished)`: frees tombstones whose deleter `finished(id)` says is done.

**C++ feature: lambda capturing `this`** - `[this]() { ... SlotOffset(s) ... }` lets a small local
function use the object's members.

Edge cases tested by `SlottedPageTest.RandomOperationsMatchAModel`: 5,000 random inserts (0-299
bytes) and frees checked against a `std::map` model, including the free-space arithmetic after every step.
