# Walkthrough: `engine/include/minidb/rid.h` (M5)

**Library analogy.** A shelf mark: "box 12, pocket 3". The book can be rearranged inside the box, but
its pocket number never changes, so every index card that says "box 12, pocket 3" stays right.

## What it is
`struct RID { page_id_t page_id; std::uint16_t slot; }`: where a row lives. Indexes store it as their
value, so it is packed into one `int64`:

```
Pack() = (page_id << 16) | slot      Unpack(v) = { v >> 16, v & 0xFFFF }
```
Page ids are never negative, so packed RIDs are non-negative and sort by (page, slot).

## Edge cases
- `RID{}` has `page_id = kInvalidPageId` (-1): `IsValid()` is false. `TableHeap::Get` returns nullopt for it.
- 16 bits of slot: a 4 KB page can never have more than ~1000 slots, so 65,535 is plenty.

## What breaks if removed / changed
- Swapping the order (slot high, page low) would still be unique but would not sort by page: an index
  over RIDs would no longer visit the heap in page order.
- A RID that changes during a row's life (rows moving between pages) would leave index entries
  pointing at the wrong row: this is why the slotted page moves rows only inside a page.

## C++ notes
Plain struct with member functions; `operator<` via `Pack()` so `std::set<RID>` / `std::sort` work.
