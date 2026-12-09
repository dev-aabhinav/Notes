# Walkthrough: `engine/include/minidb/events.h` (M7)

**Library analogy.** A noticeboard by the entrance with room for 4,096 cards. Every librarian pins a card
when something worth seeing happens ("box 703 split in two", "register flushed"). Cards are numbered.
When the board is full, the oldest card is taken down. A visitor who comes back remembers the number of
the last card they read and reads everything after it. If they were away so long that some cards were
already taken down, they are told how many they missed. Next to the board is a tally sheet per kind of
card that is never erased.

```mermaid
flowchart LR
    BPM["buffer pool: evict, page_write"] --> P["Publish(type, a, b, detail)"]
    TREE["B+ tree: split, merge, new_root, root_collapse"] --> P
    LOG["log: log_flush"] --> P
    TXN["txns, locks: commit, abort, lock_wait, deadlock"] --> P
    SRV["server: query, crash_lab"] --> P
    P --> RING["ring_[seq % 4096]"]
    P --> CNT["counts_[type] (atomic, exact)"]
    RING --> S["Since(after, max, &missed)"] --> SSE["each SSE viewer, every 250 ms"]
```

## What it declares
- `EventType` (line 31): 14 kinds plus `kCount`. The comments say what `a`, `b` and `detail` mean for
  each kind, which is the contract the dashboard relies on (copied into `docs/API.md`).
  `kCount` is a trick: the number of real values, used to size the counter array (line 80) and to
  loop over all types in the API. It must stay last.
- `Event` (line 51): sequence number, wall-clock time, type, two integers and a string.
- `EventLog` (line 60):
  - `Publish` (line 64) has default arguments so callers write `Publish(EventType::kNewRoot, root_pid)`.
  - `Since` (line 68) returns copies, not references: the caller reads them after the lock is
    released, while publishers may overwrite the slots.
  - `LastSeq` (line 71) is `next_seq_ - 1`; with no events it returns 0, which is why numbering
    starts at 1 (line 79). Then "after 0" means "everything".
  - `Count` (line 74) reads an atomic without the mutex.

## Why only *notable* events (line 5)
A page hit happens millions of times a second. Publishing each one would put a mutex in the hottest
path of the engine and flood the browser. Hits, misses and log appends stay plain counters in their
components; the API reads those directly. Only things a person wants to *see* individually become events.

## C++ features first used here
- **`std::array<std::atomic<std::uint64_t>, N> counts_{}`** (line 80). `std::array` is a fixed-size array
  that knows its size (`<array>`). Atomics cannot be copied, so the array cannot be filled with
  `= {0, 0, ...}` from a list of copies; `{}` value-initializes every element to 0 in place.
- **`std::vector<Event> ring_ = std::vector<Event>(kCapacity);`** (line 78): a default member
  initializer that creates 4,096 default events. Written with `=` and parentheses on purpose:
  `std::vector<Event> ring_{kCapacity}` would try to make a vector containing *one* element (braces prefer
  the initializer-list constructor).
- **`mutable std::mutex mu_`** (line 77): `Since` is `const` but must lock. (`mutable` was introduced in M3.)

## Edge cases
- A reader asking for `after` beyond the newest event gets nothing (not an error). The server clamps such
  values (a client remembering a previous run of the server); see `server/src/api.cpp.md`.
- Sequence numbers are 64-bit: at a million events a second they last 580,000 years.
- `detail` is a `std::string`, so publishing can allocate. That is acceptable for notable events only.

## What breaks if removed
- Without the ring buffer bound: an SSE viewer that stalls would make the engine keep every event in
  memory forever.
- Without `missed`: the dashboard could not tell "nothing happened" from "you missed 3,000 events".
- Without the separate counters: totals would be wrong whenever events fall off the ring.
