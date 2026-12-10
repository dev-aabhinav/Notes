# `worker/internal/mediatest/mediatest.go`

## What this file is for
Generates tiny test videos on demand with FFmpeg's **built-in test sources**
(the project rule: no copyrighted or real footage in tests):
- `testsrc2`: a moving colour test pattern with a frame counter;
- `sine=frequency=440`: a 440 Hz tone (the note A).
`-f lavfi` tells FFmpeg the "input" is a filter graph, not a file.

## API
- `Make(t, Clip{Seconds, Width, Height, Audio, Rotate, Ext})` → path in a
  fresh `t.TempDir()` (deleted automatically after the test).
  - H.264 with `-preset ultrafast` (speed over size: a 1 s clip takes about
    50 ms) and `-pix_fmt yuv420p` (the pixel format every player supports).
  - `.webm` uses VP9 + Opus instead (WebM does not allow H.264), with the
    fastest VP9 settings.
  - Rotation is added afterwards with `-display_rotation` and `-c copy`
    (copy streams without re-encoding), which is what a phone's metadata looks like.
- `AudioOnly(t)` → an `.m4a` with no video.
- `Require(t)` → skip if `ffmpeg`/`ffprobe` are not on `PATH`. CI installs
  FFmpeg, and I check the skip list before each push, so in CI these tests
  always run.

Generating per test (instead of committing sample files) keeps the repo
small, guarantees no copyrighted bytes, and lets each test ask for exactly
the property it checks.
