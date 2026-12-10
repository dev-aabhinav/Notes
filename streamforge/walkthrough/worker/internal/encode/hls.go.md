# `worker/internal/encode/hls.go`

## What this file is for (plain English first)
This is the editing room's copy machine. It builds the one FFmpeg command
that turns the original into every rendition at once, each cut into short
numbered reels (segments) with a reel list (playlist), runs it, and reports
how far along it is.

Film-studio picture: instead of screening the original five times to make
five copies, the editor screens it **once** and a splitter feeds five copy
machines in parallel. Every machine is told to start a new reel at exactly
the same moments, so the projectionist can swap between copies at any reel
change without the audience noticing.

```mermaid
flowchart LR
    S[source file] --> D[decode once]
    D --> SP{split}
    SP --> A[scale 426x240] --> EA[x264 400k cap] --> HA[240p/ seg_*.ts + index.m3u8]
    SP --> B[scale 640x360] --> EB[x264 800k cap] --> HB[360p/ ...]
    SP --> C[scale 1280x720] --> EC[x264 2800k cap] --> HC[720p/ ...]
```

## Concepts introduced here
- **Encoding / transcoding**: compressing video. Transcoding = decoding one
  compressed format and encoding another.
- **H.264 / libx264**: the most widely supported video codec; `libx264` is
  the open-source encoder FFmpeg uses for it.
- **Keyframe (I-frame)**: a frame stored whole. Other frames store only
  differences from neighbours, so decoding can only *start* at a keyframe.
  A segment must start with one.
- **GOP** (group of pictures): a keyframe plus the frames depending on it.
  Forcing keyframes every 2 s gives 2-second GOPs.
- **Segment alignment**: segment N of every rendition covers the same time
  span. Required for seamless quality switching.
- **CRF** (constant rate factor): x264's "constant quality" mode. You pick a
  quality (lower = better; 23 is the default) and the encoder spends as many
  bits as each scene needs.
- **VBV** (`-maxrate`/`-bufsize`): the "video buffering verifier", a model of
  the player's buffer. `-maxrate 2800k -bufsize 5600k` means: averaged over
  roughly 2 seconds, never more than 2800 kbps. CRF + VBV = "capped quality".
- **Filter graph** (`-filter_complex`): FFmpeg's pipeline of processing steps
  written as text: `[input]filter[output];...`.
- **Goroutine + pipe**: reading a child process's output while it runs.
- **`exec.CommandContext`**: kills the process when the context ends
  (timeout, shutdown, lost lease).

## Block by block

### The constants
`SegmentSeconds = 4`, `KeyframeSeconds = 2`, `CRF = 23`, `Preset =
"veryfast"`. Exported so tests and docs refer to one source of truth.
`veryfast` (ADR 0010): x264 presets trade encode time for file size;
`veryfast` is about 2-3x faster than `medium` for files ~10-20% larger.

### `Args`: the command line (a pure function)
Pure = no side effects, same input → same output. That makes it trivial to
test (`TestArgs`) and to print for the docs (VIDEO_PIPELINE.md shows its
exact output).

Global options:
- `-hide_banner -nostdin -y`: no version banner; **never read the keyboard**
  (a child process waiting for input would hang forever); overwrite outputs.
- `-loglevel error`: stderr carries only errors, so its last line is a useful
  error message.
- `-nostats -progress pipe:1`: replace the human progress line with
  machine-readable `key=value` blocks on stdout (fd 1).
- `-map_metadata -1`: drop all metadata. **Privacy**: phone videos often
  embed the GPS coordinates where they were filmed.

Per rendition (the loop):
- `-map [v0]`: this output takes filter-graph output `v0`.
- `-map 0:a:0` (only if the source has audio): input 0, audio stream 0. A
  source with a commentary track keeps only the first.
- `-c:v libx264 -preset veryfast -profile:v high`: High profile gives better
  compression than Main/Baseline and every device of the last decade decodes it.
- `-crf 23 -maxrate Xk -bufsize 2Xk`: capped quality (above).
- `-force_key_frames expr:gte(t,n_forced*2)`: an expression FFmpeg evaluates
  per frame: "force a keyframe when time ≥ 2 × (keyframes forced so far)".
  Result: keyframes at 0, 2, 4, 6 s... **in every rendition**, because they
  all see the same timestamps.
- `-sc_threshold 0`: turn off scene-cut keyframes. x264 normally adds a
  keyframe at a hard cut. That is good for quality but different renditions
  could then be cut into segments at different places.
- `-c:a aac -b:a 96k|128k -ac 2 -ar 48000`: AAC stereo 48 kHz.
- `-f hls -hls_time 4`: the HLS muxer starts a new segment at the first
  keyframe at or after each 4 s mark. With keyframes every 2 s that is
  exactly every 4 s.
- `-hls_playlist_type vod`: write the full list with `#EXT-X-ENDLIST` (a
  finished film, not a live broadcast).
- `-hls_flags independent_segments`: adds `#EXT-X-INDEPENDENT-SEGMENTS`,
  promising every segment starts with a keyframe.
- `-hls_segment_filename .../seg_%05d.ts` then `.../index.m3u8`: `%05d` is
  the segment number padded to 5 digits (seg_00000.ts). Fixed names make
  re-runs overwrite the same keys (idempotent).

### `filterGraph` and `scale`
For two renditions it produces:
```
[0:v]split=2[s0][s1];[s0]scale=426:240,setsar=1,format=yuv420p[v0];[s1]scale=640:360,setsar=1,format=yuv420p[v1]
```
- `[0:v]`: input 0's video. `split=2` duplicates the decoded frames.
- `scale=W:H`: resize. FFmpeg has already applied the phone's rotation
  flag while decoding (auto-rotate is on by default), so the frames are
  upright and W x H are the displayed size from the probe.
- `setsar=1`: square pixels (SAR = sample aspect ratio).
- `format=yuv420p`: 8-bit 4:2:0 colour, the only H.264 format all browsers
  decode. 10-bit HDR phone video gets converted (looks flatter; a known gap).
- One rendition: no `split` (a split with one output is legal but pointless).
- `strings.Builder` + `fmt.Fprintf`: efficient string building in Go.

### `Encode`
Creates `outDir/<name>/` for each rendition (FFmpeg's HLS muxer does not
create directories), then calls `run` with a stdout reader for progress.

### `readProgress`
FFmpeg prints blocks like:
```
frame=120
out_time_us=4004000
...
progress=continue
```
- We only need `out_time_us` (microseconds of output written). Fraction done
  = out_time / duration, capped at 1 (audio can run slightly past video).
- `"N/A"` appears before the first frame; `ParseInt` fails and we skip it.
- `strings.CutPrefix` returns the rest and whether the prefix was there.
- After the loop, `io.Copy(io.Discard, r)` keeps draining. **Why**: a pipe
  has a small buffer (64 KB on Linux). If we stopped reading, FFmpeg would
  block writing progress and the encode would freeze.

### `run`: executing FFmpeg safely
- No shell: arguments go straight to the program, so nothing in a path can
  become a command.
- stderr into a `bytes.Buffer` (small because of `-loglevel error`).
- `cmd.StdoutPipe()` + a goroutine that consumes it; `done` is closed when it
  finishes. Go's rule: **read the pipe to the end before `Wait`**, because
  `Wait` closes it.
- On failure:
  - if our context ended (timeout, shutdown, lease lost), return
    `ctx.Err()`: FFmpeg was killed by us, not broken;
  - otherwise wrap `ErrFFmpeg` with the exit status and FFmpeg's last error
    line, so callers can `errors.Is(err, ErrFFmpeg)`.

### `lastLine`
The real error is the last thing FFmpeg prints. Cut to 300 bytes and made
valid UTF-8 (`strings.ToValidUTF8`), because Postgres rejects invalid UTF-8
in a text column (the M3 lesson).

## Tests (`encode_test.go`)
- `TestArgs`: exact filter graph, per-rung caps, keyframe flags, HLS flags,
  metadata stripping; no audio flags for a silent source; no split for one rung.
- `TestEncodeLadderAligned`: a real 9 s 1280x720 encode → 4 renditions with
  **identical** `#EXTINF` lists (4, 4, 1), correct sizes, audio present,
  bitrate within a generous bound of the cap, progress reaching ~100%.
- `TestEncodeRotatedSilent`: a stored-landscape clip flagged "rotate 90"
  comes out upright 240x320 with **no** rotation flag left (a leftover flag
  would make players rotate it a second time).
- `TestEncodeFailures`: junk input → `ErrFFmpeg` with a one-line message; a
  200 ms timeout on a 30 s encode → `context.DeadlineExceeded`, returned
  within seconds (FFmpeg really was killed).

## What would break if removed
- `-sc_threshold 0` or `-force_key_frames`: segments drift apart between
  renditions; switching quality causes a visible jump or a stall.
- `-nostdin`: a worker can hang forever on an FFmpeg prompt.
- Draining stdout: the encode freezes once the pipe buffer fills.
- `-map_metadata -1`: users' home locations published with their videos.
- The `ctx.Err()` check: a shutdown would be recorded as an FFmpeg failure
  and use up a retry.
