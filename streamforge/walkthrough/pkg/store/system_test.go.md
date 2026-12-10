# `pkg/store/system_test.go`

## What this file is for (plain English first)
Sets up a studio in a known state (some films waiting, one being edited,
some finished, one failed, editors signed in) and checks the board reads
exactly right.

## Block by block
`TestSystemStats`:
- A helper `job(sets)` makes a 60 s video with a transcode job and applies
  an `UPDATE jobs SET ...` to put it in a chosen state. **Times are set
  explicitly** (including `run_at` for finished jobs): an M8 bug was a
  default `run_at` (insert time) giving a negative wait of -146 s.
- Jobs: due for 40 s; due for 5 s; a retry due in 1 minute; one running;
  two succeeded (2 s and 6 s waits, 30 s and 90 s of processing); one dead
  (1 s wait); **one succeeded with `started_at = NULL`** (counted as
  finished but left out of the speed sums); one finished two days ago
  (outside every window).
- Workers: w1 (2 slots, 1 busy), w2 (1 slot), w1 again (a refresh, not a
  second worker), and "old" last seen a minute ago (not active).
- Checks: due 2, delayed 1, running 1, dead 1; oldest due about 40 s;
  2 active workers, 3 slots, 1 busy; 60 consecutive minute rows with 2
  succeeded and 1 dead in total; `Jobs24h` 3, `Dead24h` 1, video seconds 120, processing
  seconds 120; average wait exactly **3.25 s** ((2 + 6 + 1 + 4) / 4: the
  running job counts, the pending ones do not).
- `WorkerGone("w1")` leaves 1 active worker with 1 slot.

## What would break if removed
The speed bug above (and the negative wait) would come back unnoticed.
