# `worker/internal/encode/ladder.go`

## What this file is for (plain English first)
Before making copies of a film, the studio decides **which copies**: one for
phones on bad connections, one for laptops, one for big TVs. This file is
that decision. Given the size of the uploaded video, it returns the list of
renditions (copies) to make and their exact pixel sizes.

Two rules carry the whole file:
1. **Never make a copy bigger than the original.** Upscaling a 720p video to
   1080p adds bytes, not detail.
2. **Measure by the shorter side**, so a portrait phone video is treated like
   a landscape one turned on its side.

## Concepts introduced here
- **Rendition**: one encoded copy of the video at one size and bitrate
  ("720p"). The set of renditions is the **ladder**; each one is a **rung**.
- **"720p"**: 720 pixels on the short side. For landscape 16:9 that is
  1280x720. The "p" is "progressive" (whole frames, not interlaced halves).
- **Bitrate** (kbps = thousands of bits per second): how much data one
  second of video uses. Higher bitrate = more detail = more bandwidth.
- **Bitrate cap**: the ceiling we give the encoder for a rung (`-maxrate`,
  see `hls.go`). With constant-quality encoding the real bitrate is usually
  below the cap.
- **4:2:0 chroma subsampling** (why sizes must be even): video stores
  brightness (luma) for every pixel but colour (chroma) for each 2x2 block.
  An odd width would leave half a colour block, so H.264 encoders require
  even sizes.
- **Go struct embedding**: `type Rendition struct { Rung; Width, Height int }`
  puts all of `Rung`'s fields inside `Rendition`; you write `r.Name`, not
  `r.Rung.Name`.

## Block by block

### `Rung` and `Ladder`
```go
var Ladder = []Rung{
	{"240p", 240, 400, 96},
	{"360p", 360, 800, 96},
	{"480p", 480, 1400, 128},
	{"720p", 720, 2800, 128},
	{"1080p", 1080, 5000, 128},
}
```
- Fields: name, short side in pixels, video cap in kbps, audio kbps.
- Sorted smallest first. `Plan` relies on this (it `break`s at the first rung
  that is too big).
- Each step is roughly 1.6x to 2x the one below. Adaptive bitrate works best
  with steps like that: a viewer whose connection drops a little moves down
  one rung, not from HD straight to a blurry mess. That is why **360p was
  added** in M4 (the old 240p → 480p jump was 3.5x).
- Audio is 96 kbps on the small rungs: someone on 240p is on a weak
  connection and every kbps counts.

### `Plan(width, height)`
```go
short, long := height, width
portrait := height > width
if portrait { short, long = width, height }
```
Work out which side is shorter. A square video counts as landscape (either
way gives the same answer).

```go
for _, r := range Ladder {
	if r.Short > short { break }
	l := even(float64(long) * float64(r.Short) / float64(short))
	s := even(float64(r.Short))
	out = append(out, sized(r, s, l, portrait))
}
```
- Keep every rung whose short side fits inside the source.
- The long side scales by the same factor, which keeps the **aspect ratio**:
  1920x1080 → 240p: 1920 × 240/1080 = 426.67 → 426.
- `float64(...)` conversions: Go never converts number types silently;
  integer division `1920*240/1080` would also work here but floats make the
  rounding explicit.

```go
if len(out) == 0 {
	out = append(out, sized(Ladder[0], even(float64(short)), even(float64(long)), portrait))
}
```
A tiny source (say 160x120) fits no rung. Instead of failing, it gets one
rendition at its own size, *named* "240p" (the table's CHECK only allows
ladder names, and the player only needs some rendition). Trade-off: the name
overstates the size; the stored width/height are the truth.

### `sized`
Turns (short, long) back into (width, height) depending on orientation.

### `even`
```go
n := int(math.Floor(x/2+1e-9)) * 2
```
- Halve, round down, double → the even number at or below x.
- **Rounding down, not to nearest**: to nearest, 1281 would become 1282, one
  pixel more than the source. Small, but "never upscale" should be literally
  true.
- `+1e-9`: floating point can produce 719.9999999 for what is mathematically
  720; without the nudge that would floor to 718.
- Minimum 2 so a degenerate input can never produce a zero size.

## Examples (all pinned by `TestPlan`)
| Source | Renditions |
|---|---|
| 1920x1080 | 426x240, 640x360, 852x480, 1280x720, 1920x1080 |
| 3840x2160 (4K) | same five: 1080p is the top rung |
| 1080x1920 (portrait) | 240x426 ... 1080x1920 |
| 1000x700 | 342x240, 514x360, 684x480 (700 < 720: no 720p) |
| 160x120 | one "240p" at 160x120 |

## Edge cases
- Odd source sizes (321x241) → rounded down to even (318x240).
- Very wide or tall videos: the probe already rejects anything wider than
  twice the max height, so `long` stays reasonable.

## What would break if removed
- Without "never upscale", a 480p upload would produce 720p and 1080p copies:
  3-4x the storage and bandwidth for no visible gain.
- Without the shorter-side rule, a portrait 1080x1920 video's best copy would
  be 608x1080, throwing away most of its detail.
- Without `even`, FFmpeg fails on odd sizes ("width not divisible by 2").
