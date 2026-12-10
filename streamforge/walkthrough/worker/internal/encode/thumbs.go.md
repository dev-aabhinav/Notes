# `worker/internal/encode/thumbs.go`

## What this file is for (plain English first)
Two kinds of pictures for the cinema lobby:
- the **poster**: one still frame shown before the video plays;
- the **contact sheet** (sprite): a grid of tiny frames, one every few
  seconds, plus a **map** (a WebVTT file) saying which tile belongs to which
  moment. When a viewer hovers over the seek bar, the player crops the right
  tile out of the sheet and shows a preview.

One sheet instead of 100 separate images: one download, one cache entry.

## Concepts introduced here
- **Sprite sheet**: many small images packed into one big image.
- **WebVTT** (`.vtt`): a text format of timed cues (`start --> end` then
  text). Built for subtitles; players also use it for thumbnail tracks.
- **Media fragment** `#xywh=x,y,w,h`: a URL suffix meaning "this rectangle of
  the image".
- **Seeking with `-ss` before `-i`**: input seeking. FFmpeg jumps to the
  keyframe before the time and decodes forward to the exact frame: fast and
  accurate.
- **FFmpeg filters**: `fps` (resample to N frames per second), `scale` with
  `force_original_aspect_ratio=decrease` (fit inside a box), `pad` (add bars),
  `tile=CxR` (lay frames out in a grid).
- **JPEG quality `-q:v`**: 2 (best) to 31 (worst) for FFmpeg's JPEG encoder.

## Block by block

### Constants
160x90 tiles (16:9), at most 100 tiles, 10 columns. A 100-tile sheet is
1600x900 and in the benchmark weighed ~130 KB for 60 tiles.

### `Poster`
- Time = duration / 10. The first frame is often black or a fade-in.
- Size: shrink factor `min(1, 720/shorter side)`, so the shorter side is at
  most 720 and small videos are not upscaled; sizes made even with `even`
  from `ladder.go`.
- `-frames:v 1`: write one frame. `-q:v 3`: good quality.
  `-map_metadata -1`: no metadata (privacy), as for the video.

### `SpritePlan` and `PlanSprite`
```go
interval := max(1, int(math.Ceil(secs/MaxTiles)))
tiles := max(1, int(math.Ceil(secs/float64(interval))))
```
- Up to 100 s: one tile per second. Longer: one tile every
  `ceil(duration/100)` s, so tiles never exceed 100 (250 s → every 3 s →
  84 tiles; 600 s → every 6 s → 100 tiles).
- Columns = min(10, tiles); rows = tiles / columns rounded up
  (`(a + b - 1) / b` is integer ceiling division).
- `math.Max(duration, 0.001)`: a zero duration still yields one tile.
- `TestPlanSprite` also loops over every length up to 2 hours checking the
  100-tile limit and that the grid holds all tiles.

### `Sprite`
```
fps=1/I,scale=160:90:force_original_aspect_ratio=decrease,pad=160:90:(ow-iw)/2:(oh-ih)/2:black,setsar=1,tile=10xR
```
- `fps=1/I`: one frame every I seconds.
- `scale ... decrease`: fit inside 160x90 keeping the shape; `pad` centres it
  on black (portrait frames get side bars instead of being squashed).
- `tile=10xR`: arrange into the grid; `-frames:v 1`: output the single grid
  image. `-an`: ignore audio.

### `SpriteVTT` and `vttTime`
```
WEBVTT

00:00:00.000 --> 00:00:01.000
sprite.jpg#xywh=0,0,160,90
```
- One cue per tile: tile i covers [i·I, (i+1)·I), the last one cut at the
  video's end. Position: column `i % columns`, row `i / columns`.
- The image URL is **relative** (`sprite.jpg`): resolved next to the .vtt
  wherever it is served from.
- `vttTime` always writes hours (`HH:MM:SS.mmm`); WebVTT requires them for
  times ≥ 1 hour and allows them always.
- A zero-length last cue (rounding) is skipped.

## Tests
- `TestPlanSprite`, `TestSpriteVTT` (first cue, the wrap to row 2 at tile
  10, last cue ending at 11.5 s, 12 cues, hour formatting).
- `TestThumbnails` (real FFmpeg): a 1920x1080 clip gives a 1280x720 poster
  and a 1600x180 sprite (12 tiles = 10 + 2 → 2 rows).

## What would break if removed
- The 100-tile cap: a 10-minute video would produce a 600-tile sheet of
  several MB, slow to load for a hover preview.
- Letterboxing: portrait previews would be squashed.
- Poster at 10%: many posters would be black frames.
