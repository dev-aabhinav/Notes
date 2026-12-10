# `worker/internal/probe/probe.go`

## What this file is for (plain English first)
The browser *declared* a type, size and duration. Anyone can lie to an API.
This file asks **ffprobe** (FFmpeg's inspection tool) what the bytes really
are. Film-studio picture: the editor screens the reel before cutting it, and
sends back anything that isn't film.

## Concepts introduced here
- **Container vs codec.** `.mp4`, `.mkv`, `.webm`, `.mov` are *containers*:
  boxes holding streams. *Codecs* (H.264, VP9, AAC, Opus) are how each
  stream is compressed. A `.mp4` can hold H.264 or HEVC; a `.webm` holds VP9
  or AV1. ffprobe reports both.
- **Stream**: one track in the container: video, audio, subtitles, cover art.
- **Display rotation.** Phones record the sensor's landscape frame and store
  "rotate 90°" as metadata (a *display matrix*). The pixels are 1920×1080 but
  viewers see a 1080×1920 portrait video.
- **`os/exec`**: runs another program. `exec.CommandContext(ctx, name,
  args...)` kills it if `ctx` ends (here a 2-minute timeout).

## `Probe`
```go
cmd := exec.CommandContext(ctx, "ffprobe", "-v", "error", "-print_format", "json",
    "-show_format", "-show_streams", path)
```
- Arguments go to ffprobe directly, **no shell**, so a strange filename can
  never become a command (no shell injection). We also never use the user's
  filename: the handler names the file `source`.
- `-v error`: only errors on stderr; `-print_format json`: machine-readable output.
- **Error classification**, the key decision:
  - ffprobe ran and **exited non-zero** (`*exec.ExitError`) and our timeout did
    not fire → the file is unreadable → `queue.Permanent`. Retrying won't help.
  - anything else (ffprobe not installed, timeout) → plain error → retried.
    That's our infrastructure's fault, not the user's file.
- The message drops ffprobe's leading `"<path>: "`, because users will see it
  (M6) and our temp paths are internal. Found in the manual run; the test
  now checks for it.

## `parse`
Decodes only the fields we use (a struct with `json` tags; unknown fields are
ignored by default in `json.Unmarshal`).
- The **first real video stream** wins. Cover art in a music file is a
  "video" stream with `disposition.attached_pic = 1`; skipping it means an
  MP3 with album art is correctly "no video stream".
- Any audio stream → `HasAudio` (M4 needs to know whether to encode audio).
- Rotation of ±90° → swap width and height. `info.Rotation%180 != 0` catches
  90, -90 and 270.
- Duration comes from the *format* (container) as a string like `"2.000000"`;
  parsed with `strconv.ParseFloat`; NaN/Inf/negative leave it 0, which
  `Validate` rejects.

## `rotation`
Reads `side_data_list[].rotation` (FFmpeg 5+, verified with 6.1 locally: a
90° clip reports `rotation: 90`) and falls back to the older `tags.rotate`.
Rounds to a multiple of 90.

## `Validate`
All failures are permanent: duration unknown or over the limit; picture
smaller than 2×2; taller than `MaxHeight` (2160, 4K) or wider than twice that
(ultra-wide sanity limit). The real duration check matters because the
browser's declared duration (checked by the API) could be a lie.

## `firstLine`
First line of stderr, at most 300 bytes, valid UTF-8 (see the queue's
`truncate` for why invalid bytes are dangerous), with a fallback message.

## What would break if removed
- Exit-code classification: either junk files retried 5 times, or a missing
  ffprobe binary dead-lettering every video.
- Rotation handling: portrait phone videos would get renditions chosen from
  the wrong height in M4 (a 1080p portrait video treated as 1920 tall, or
  vice versa).
