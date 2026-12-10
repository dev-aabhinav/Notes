# `web/lib/player/thumbnails.ts`

## What this file is for (plain English first)
When you hover over the seek bar, a small picture shows what's at that
moment. The worker (M4) made one big contact sheet (`sprite.jpg`, a grid
of 160x90 stills) and an index card (`sprite.vtt`) saying "from 0:10 to
0:11, use the still at x=160, y=0". This file reads the index card and,
given a time, finds the right still.

```mermaid
flowchart LR
    V[sprite.vtt text] --> P[parseThumbnailVtt]
    P --> C[(cues: start, end, url, x, y, w, h)]
    T[hover time t] --> F[findCue: binary search]
    C --> F --> R[tile to show]
```

## Concepts introduced here
- **WebVTT**: a text format for timed cues (normally subtitles). Here each
  cue's text is an image URL with a **media fragment** `#xywh=x,y,w,h`
  naming a rectangle of the image.
- **URL resolution**: `new URL("sprite.jpg", vttUrl)` turns a relative name
  into an absolute URL next to the `.vtt`, the same way a browser resolves
  a relative link.
- **Binary search**: halve the search range each step: about 7 steps for
  100 cues instead of up to 100. Called on every mouse move.
- **Robust parsing**: skip bad entries instead of failing the whole file.

## Block by block
- `parseVttTime("01:02:03.456")`: regex with optional hours → seconds,
  NaN when malformed.
- `parseThumbnailVtt(text, vttUrl)`: split into blocks on blank lines
  (`\r?\n` handles Windows line endings). In each block find the
  `-->` line (an optional cue id may come before it), parse start and end
  (ignoring cue settings after the end time), parse the next line as
  `url#xywh=...`, skip anything malformed, and resolve the URL. Sort by
  start.
- `findCue(cues, t)`: standard binary search with start inclusive and end
  exclusive. If `t` is up to 1 s past the last cue (rounding at the very
  end of the video), return the last tile; otherwise null.

## Tests (`thumbnails.test.ts`, 7 tests)
Times with and without hours; malformed times rejected; parses the
worker's real output format and resolves the image URL; Windows line
endings, cue ids and cue settings; broken cues skipped; cue boundaries
(start inclusive, end exclusive); clamping just past the end and null far
outside.

## What would break if removed
- URL resolution: the browser would look for `sprite.jpg` on the web
  app's host, not the media host, so no previews appear.
- Skipping bad cues: one malformed line would remove every preview.
- The clamp: hovering the very end shows nothing.
