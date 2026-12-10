# `web/lib/views/playClock.test.ts`

## What this file is for (plain English first)
Replays exact sequences of play/pause/buffer through the stopwatch and
checks the readings. Fast (no real time passes) and deterministic.

## Block by block
- "counts only time spent playing": play 0→4000, buffer 4000→6000, play
  6000→9000 → 7000 ms.
- "ignores repeated events": two `playing` or two `stopped` in a row don't
  double or lose time.
- "records each part of the video reached once": positions in a 100 s
  video map to buckets 0, 10, 19 (0 s and 3 s share bucket 0; the end clamps to 19); bad durations are
  ignored; a second take is empty.
- "gives back a take that could not be sent": the next take includes it.

## What would break if removed
A small slip (counting the running stretch twice in `take`) would inflate
every viewer's watch time.
