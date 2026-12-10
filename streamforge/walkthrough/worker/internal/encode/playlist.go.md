# `worker/internal/encode/playlist.go`

## What this file is for (plain English first)
FFmpeg writes one reel list (media playlist) per rendition. The player first
needs a **list of lists**, the master playlist, that says for each copy how
big it is, which codecs it uses and **how much bandwidth it needs**. The
projectionist (the player) uses that bandwidth number to decide which copy to
show, so it must be honest. This file measures the real segments on disk and
writes the master playlist from those measurements.

```mermaid
flowchart LR
    P[240p/index.m3u8] -->|ReadPlaylist| S[segments: duration + bytes]
    S -->|Bandwidth| B[peak, average bits/s]
    T[240p/seg_00000.ts] -->|Codecs via ffprobe| C["avc1.640015,mp4a.40.2"]
    B --> M[MasterPlaylist]
    C --> M
    M --> F[master.m3u8]
```

## Concepts introduced here
- **Media playlist** (`index.m3u8`): `#EXTINF:<seconds>,` followed by a
  segment file name, repeated, ending with `#EXT-X-ENDLIST` for VOD.
- **Master (multivariant) playlist**: one `#EXT-X-STREAM-INF:` line per
  rendition followed by its playlist's URI.
- **BANDWIDTH**: per the HLS spec (RFC 8216 §4.3.4.2), the **peak** bitrate
  of the rendition in bits per second. The player picks the highest
  rendition whose BANDWIDTH fits its measured throughput.
- **AVERAGE-BANDWIDTH**: the average bitrate; optional but helps players and
  is a better number for cost estimates.
- **CODECS / RFC 6381 codec strings**: `avc1.PPCCLL` for H.264 (profile,
  constraint flags, level, each as two hex digits), `mp4a.40.2` for AAC-LC.
  Lets the player skip renditions it cannot decode before downloading them.
- **H.264 level**: a limit on decoding work (resolution × frame rate ×
  bitrate). Level 3.1 covers 720p30, 4.0 1080p30, 4.2 1080p60. x264 picks it.
- **`bufio.Scanner`**: reads a file line by line.

## Block by block

### `Segment` and `ReadPlaylist`
- Line by line: `#EXTINF:4.000000,` sets the duration for the next URI;
  `strings.Cut` splits at the first comma (the part after it is an optional
  title). Other `#` tags and blank lines are skipped. Any other line is a
  segment URI: stat the file next to the playlist for its size.
- `dur = -1` means "no #EXTINF seen yet"; a URI without one is an error, as
  is a bad number or a playlist with no segments. All tested in
  `TestReadPlaylistErrors`.

### `Bandwidth`
```go
for _, s := range segs {
	b := float64(s.Bytes) * 8
	bits += b; secs += s.Duration
	if s.Duration >= SegmentSeconds/2.0 && s.Duration > 0 {
		peakF = max(peakF, b/s.Duration)
	}
}
```
- Bytes × 8 = bits. Peak = the highest per-segment bits/second; average =
  all bits / all seconds.
- **Short segments are left out of the peak.** The last segment is whatever
  is left over (0.03 s is possible). Every segment carries fixed MPEG-TS
  overhead (tables and headers), so a tiny one can show an absurd bitrate.
  Counting it would make the player think the rendition needs far more
  bandwidth than it does, and pick a lower quality than it could afford.
  Threshold: half the target duration (2 s).
- If every segment is short (a video under ~2 s), the peak falls back to the
  average so it is never 0.
- These numbers **include audio and container overhead**, because that is
  what actually crosses the network. That is why a rendition's measured
  bitrate can exceed its *video* cap (the 1080p portrait benchmark averaged
  5285 kbps against a 5000 kbps video cap).
- `max(a, b)` and `min` are Go 1.21+ built-ins.

### `Variant` and `MasterPlaylist`
```
#EXTM3U
#EXT-X-VERSION:6
#EXT-X-INDEPENDENT-SEGMENTS
#EXT-X-STREAM-INF:BANDWIDTH=325992,AVERAGE-BANDWIDTH=317519,RESOLUTION=426x240,CODECS="avc1.640015,mp4a.40.2"
240p/index.m3u8
```
- Smallest first. **Relative URIs** (`240p/index.m3u8`): the player resolves
  them against the master's URL, so the same files work from MinIO, R2 or
  the CDN without rewriting.
- `RESOLUTION` lets a player on a small screen skip big renditions.
- Why we write it instead of FFmpeg (`-master_pl_name`): FFmpeg's BANDWIDTH
  comes from the configured bitrates, not the actual output, and our
  constant-quality output is usually well below the cap. Measured numbers are
  more honest (ADR 0024).

### `Codecs` and `avc1`
- Runs ffprobe on the rendition's first segment and reads each stream's codec
  name, profile and level.
- `avc1("High", 31)` → `avc1.64001f`: `64` = High profile, `00` = no
  constraint flags, `1f` = 31 in hex (level 3.1). `%02x` formats as two
  lower-case hex digits.
- Audio: AAC → `mp4a.40.2` (MPEG-4 audio, object type 2 = AAC-LC).
- **Silent video → no `mp4a`**. Some players wait for an audio track that
  never comes if CODECS promises one.
- No H.264 stream at all → error (something went very wrong).

## Tests
- `TestReadPlaylistAndBandwidth`: hand-made playlist and files with known
  sizes (peak 400,000; average exactly 301,176 = 2,560,000 bits / 8.5 s; the
  0.5 s segment ignored for peak); the all-short fallback.
- `TestMasterPlaylist`: exact text.
- `TestAvc1`: High 3.1/4.0/1.3, Main, Constrained Baseline.
- `TestEncodeLadderAligned` (real encode): codecs start `avc1.6400` and end
  `,mp4a.40.2`; peak ≥ average.

## What would break if removed
- Without measured BANDWIDTH: players would trust the cap (too high for most
  content) and start on lower quality than needed, or, with an understated
  number, pick a rendition they cannot sustain and stall.
- Without the short-segment rule: the tiny last segment would dominate the peak.
- Without CODECS read-back: guessing the level would be wrong for some sizes
  and frame rates, and a strict player could refuse the stream.
