# `web/lib/player/thumbnails.test.ts`

## What this file is for (plain English first)
Proves the index-card reader works on the worker's real format and on
messy input, so seek previews never break playback.

## Block by block
- A fixture string `sample` in exactly the format
  `worker/internal/encode/thumbs.go` writes (three cues, the last one
  shorter: 2.0 to 2.5 s), with `VTT_URL =
  https://media.test/videos/v1/thumbs/sprite.vtt`.
- `parseVttTime`: `00:01:05.500` → 65.5, `01:02:03.456` → 3723.456,
  `02:03.000` → 123 (no hours); `1:2:3` and `""` → NaN.
- `parseThumbnailVtt`: three cues; the second equals
  `{start 1, end 2, url https://media.test/videos/v1/thumbs/sprite.jpg,
  x 160, y 0, w 160, h 90}`, which proves relative-to-absolute URL
  resolution. CRLF line endings, a cue id (`cue-1`) and cue settings
  (`align:start`) parse the same. A file with a bad time and a cue with no
  `#xywh` keeps only the good cue; an empty file gives `[]`.
- `findCue`: 0 and 0.999 → first tile, 1 → second (start inclusive, end
  exclusive), 2.2 → third; 2.6 (just past the end) → last tile; 10, -1 and
  an empty list → null.

## What would break if removed
A change to the VTT writer in the worker, or a parsing shortcut, could
silently break previews; these tests pin the contract between the two.
