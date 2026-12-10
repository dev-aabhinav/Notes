# `web/lib/views/playClock.ts`

## What this file is for (plain English first)
The usher's **stopwatch**. It runs only while the film is actually on
screen: it starts when frames play and stops on pause, seek, buffering,
the end, or when the tab is hidden. It also notes which twentieths of the
film the viewer reached. Every 10 s the usher reads the stopwatch, writes
the time on the ticket and resets it.

## Concepts introduced here
- **Pure logic kept apart from the browser**: no timers, no DOM. The caller
  passes `now` in, so a test can replay "play 4 s, buffer 2 s, play 3 s"
  exactly, with no waiting.
- **Banked time and a running stretch**: `banked` holds finished stretches;
  `since` marks the start of the one still running. `take` adds both and
  restarts the running one from `now`, so time is never counted twice.
- **Give back**: if a heartbeat can't be sent (offline, 503), the time
  goes back in the bank and rides along with the next one. Nothing is lost
  and nothing is double-sent.
- **Buckets as a Set**: the 5% parts reached since the last take, each once.

## Block by block
- `BUCKETS = 20` (matches the server's `RetentionBuckets`).
- `playing(now)`: starts a stretch unless one is running (so duplicate
  events are harmless).
- `stopped(now)`: banks the running stretch.
- `reached(position, duration)`: ignores NaN/Infinity durations (metadata
  not loaded yet); the last bucket is clamped so position = duration lands
  in bucket 19.
- `take(now)`: returns `{watchedMs, buckets}` sorted, and clears.
- `giveBack(t)`.

## Tests (`playClock.test.ts`)
- counts only time spent playing (buffering excluded);
- ignores repeated events;
- records each part reached once;
- gives back a take that could not be sent.

## What would break if removed
The player could only report wall-clock time on the page, which would
count a paused or buffering tab as watching.
