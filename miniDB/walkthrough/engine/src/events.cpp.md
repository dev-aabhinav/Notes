# Walkthrough: `engine/src/events.cpp` (M7)

**Library analogy.** Pinning a card: take the next number, write the card, put it in slot
`number mod 4096` (on top of whatever card was there), and add a tick to the tally sheet.

## `ToString` (line 7)
A `switch` over every enumerator with no `default:`. That is deliberate: if someone adds an `EventType`
and forgets a name here, the compiler warns (`-Wswitch`), and our warnings are errors in CI.
`kCount` falls through to `"?"`.

## `Publish` (line 29)
1. Time first, outside the lock: `system_clock` (wall time), converted to milliseconds since the epoch.
   Wall time because the browser shows it as a time of day. (Durations elsewhere use `steady_clock`,
   which never jumps when the system clock is adjusted.)
2. The counter is incremented **before** taking the lock: it is atomic and needs no mutex.
3. Under the mutex: take `next_seq_`, overwrite slot `seq % kCapacity`, then store `seq + 1`.
   Because the number is taken and the slot written under the same lock, slots always hold consecutive
   numbers. That is what makes `Since` simple (the comment at line 36 says so).
4. `e.detail = std::move(detail)`: the parameter was taken by value, so the caller's string was copied
   (or moved) once into it; moving it into the slot avoids a second copy.

## `Since` (line 49)
```
newest      = next_seq - 1
oldest_kept = newest - 4096 + 1   (or 1 while fewer than 4096 were published)
from        = max(after + 1, oldest_kept)
missed      = from - (after + 1)  if the reader fell behind, else 0
```
Example: 5,000 events published, the reader last saw 100. Oldest kept is 905, so it gets 905..5000
(capped at `max`) and `missed = 905 - 101 = 804`.

## C++ features first used here
- **`std::chrono::system_clock` vs `steady_clock`.** Both are clocks from `<chrono>`. `system_clock` is
  the calendar time (can jump backwards when NTP corrects it); `steady_clock` only moves forward, so it is
  the right one for measuring durations. `duration_cast<milliseconds>(...)` converts units explicitly.

## Edge cases
- `after` ≥ `newest`: `from > newest`, the loop does not run, empty result, `missed = 0`.
- Two publishers at once: the mutex orders them; the test `ConcurrentPublishersNeverLoseOrDuplicateSequenceNumbers`
  checks 2,000 events from 4 threads come out numbered 1..2000.

## What breaks if removed
- Taking the number outside the lock (just `fetch_add` on `next_seq_`): two threads could write their
  slots in the opposite order, so a reader could see number 11 before 10 was written, and read a
  half-written slot.
