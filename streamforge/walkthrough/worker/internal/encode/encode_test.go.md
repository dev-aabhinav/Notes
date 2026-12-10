# `worker/internal/encode/encode_test.go`

## What this file is for (plain English first)
Proof that the copy machine works: first quick checks of the pure maths
(ladder sizes, playlist parsing, bandwidth, VTT), then real FFmpeg encodes of
generated test patterns (FFmpeg's `testsrc2` picture and a sine tone, no
real footage).

## Structure
Two halves:
1. **Pure tests** (no FFmpeg, milliseconds): `TestPlan`, `TestArgs`,
   `TestReadPlaylistAndBandwidth`, `TestReadPlaylistErrors`,
   `TestMasterPlaylist`, `TestAvc1`, `TestPlanSprite`, `TestSpriteVTT`,
   `TestReadProgress`, `TestLastLine`.
2. **FFmpeg tests** (skipped if FFmpeg is missing via `mediatest.Make` /
   `mediatest.Require`; CI installs it): `TestEncodeLadderAligned`,
   `TestEncodeRotatedSilent`, `TestThumbnails`, `TestEncodeFailures`.

The file is `package encode` (an *internal* test, not `encode_test`), so it
can test unexported helpers like `avc1`, `readProgress`, `lastLine`, `even`.

## Notable techniques
- **Table-driven tests**: a slice of `{input, want}` structs and one loop.
  Adding a case is one line (`TestPlan`, `TestAvc1`, `TestPlanSprite`).
- **`sizes()` helper** turns renditions into `"240p=426x240 ..."` so a
  failure shows the whole ladder at once.
- **`writePlaylist`** builds a fake playlist with segment files of exact
  sizes, so bandwidth maths can be checked against hand-computed numbers.
- **`probeStreams`** runs ffprobe and parses its JSON into
  `"video|W|H audio"`, adding `|rotated` if a rotation flag survived.
  - Lesson: with `compact` output, an MPEG-TS file lists each stream twice
    (once under "programs", once under "streams"), so the first version
    of this helper gave confusing output. JSON + reading only `streams` fixed it.
  - Lesson 2: `W, H int \`json:"width"\`` gives *both* fields the same tag,
    and Go's JSON decoder then ignores both. Each field needs its own tag.
- **Testing cancellation**: `TestEncodeFailures` gives a 30 s encode a
  200 ms deadline and checks both the error (`context.DeadlineExceeded`) and
  the time taken (< 5 s), proving FFmpeg is killed, not waited for.

## What each FFmpeg test proves
| Test | Proves |
|---|---|
| `TestEncodeLadderAligned` | one run makes 4 renditions; identical segment timings (4, 4, 1 s) in all; right sizes; audio; codec strings; bitrates within bounds; progress reaches ~100% |
| `TestEncodeRotatedSilent` | rotation handled: upright output, no leftover flag; silent video → no `mp4a` in CODECS |
| `TestThumbnails` | poster capped at 720 short side; sprite grid size matches the plan |
| `TestEncodeFailures` | junk → `ErrFFmpeg` with a one-line message; deadline → killed promptly |

## What would break if removed
Any regression in segment alignment, rotation, codec strings or
cancellation would only show up in a real player, much later and much
harder to debug.
