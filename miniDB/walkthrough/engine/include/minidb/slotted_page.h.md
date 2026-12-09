# Walkthrough: `engine/include/minidb/slotted_page.h` (M5)

**Library analogy.** A box with a numbered list glued inside the lid ("pocket 0: 3 cm from the back,
5 cm thick; pocket 1: ..."). Books are stacked from the back of the box toward the lid; the list grows
from the lid toward the back; free space is in the middle. To find book 1 you read line 1 of the list.
You can push all books together (compaction) and only update the list: the pocket numbers stay.

## Layout

```
0      8 page LSN
8      4 page_type = 3
12     4 next_page
16     2 num_slots
18     2 free_end          rows occupy [free_end, 4096)
20     4 reserved
24   ... slots: (offset u16, length u16)
             free space
free_end ... rows: [deleted_by u64][row bytes]
```

```mermaid
flowchart LR
    H["header 24 B"] --> S["slot 0 | slot 1 | slot 2 ->"] --> F["free"] --> R["<- row 2 | row 1 | row 0"]
```

## Slot states
| State | How to tell | Meaning |
|---|---|---|
| free | offset == 0 | reusable by the next insert |
| live | offset != 0, deleted_by == 0 | a row |
| tombstone | offset != 0, deleted_by == T | deleted by transaction T; bytes kept for T's rollback |

## Operations
- `Insert(row)`: reuse the lowest free slot (or append a slot, 4 bytes), need 8 + row bytes. If the
  total free space suffices but not in one piece, `Compact()` first. Returns the slot or -1.
- `MarkDeleted(slot, T)` / `Unmark(slot)`: live <-> tombstone (delete / its rollback).
- `Free(slot)`: offset := 0 (rollback of an insert, or reclaiming a tombstone).
- `ReclaimTombstones(finished)`: frees tombstones whose deleter has finished.
- `Compact()`: copy the used rows out, write them back packed at the end, update offsets, drop
  TRAILING free slots (no RID can point at them), zero the gap.

## Edge cases
- `Compact` may drop the very free slot `Insert` had chosen (it was trailing): `Insert` chooses again
  after compacting. (A bug I caught while writing it; the randomized model test covers this path.)
- A slot in the middle stays even if free: slot numbers after it must not shift.
- `kMaxRowSize = 4096 - 24 - 4 - 8 = 4060`.

## What breaks if removed
- Without slots (rows addressed by byte offset), compaction would change addresses and break indexes.
- Without the deleted_by header, a rolled-back delete could not bring the row back at the same RID
  once the space was reused.

## C++ notes
`SlottedPage` is a *view*: it holds a `char*` into a page buffer, copies nothing, and its methods use
`std::memcpy` for every u16/u64 field (the fields may be unaligned; memcpy is the defined way to read them).
