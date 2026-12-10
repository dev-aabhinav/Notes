# `worker/internal/pipeline/transcode.go`

## What this file is for (plain English first)
The handler for `transcode` jobs. In M3 it does the first stage only:
fetch the original, check it really is a video within the limits, and
record its duration and height. M4 continues in the same function with
encoding, HLS packaging, thumbnails, and marking the video ready.

Film-studio picture: the editor fetches the reel from the vault, screens it,
writes its running time and screen size on the card. (Making the copies for
every screen size is next week's job: M4.)

## `Downloader` interface
The one storage method needed. Tests can swap in a different bucket to
simulate a missing original.

## `Progress`
The JSON the studio page will show (M6): `{"step":"probe"}`, then
`{"step":"probed","width":1280,"height":720,"durationMs":60000}`.
`omitempty` leaves zero fields out of the JSON.

## `Handle`, step by step
1. `SourceOf(videoID)`: where the original is, its recorded size and the
   video's status. No original at all → permanent (nothing to process).
2. **Status not `processing`** (e.g. removed while the job waited) → return
   nil: the job is no longer relevant, and succeeding is correct.
3. **Private temp dir** per attempt (`os.MkdirTemp(WorkDir, "sf-job-*")`;
   the `*` becomes random characters), removed with `defer os.RemoveAll`
   whatever happens. A crashed attempt's leftovers can never mix with a new
   attempt's files. The local file is always named `source`: never the
   user's filename (no path tricks, no odd characters on the command line).
4. **Download** and compare bytes written with `source_bytes`. A mismatch is
   **retryable**: the user's upload was verified at completion (M2), so a
   difference now means a transfer or storage problem, not a bad file.
   A missing object is also retried (storage hiccup); if it is really gone,
   5 attempts later the job is dead and the video failed.
5. **Probe** and **Validate** (both return permanent errors for bad files).
6. **Record** duration (ms) and displayed height.
7. Report `probed` and return nil.

## Idempotency
Running twice downloads into a new temp dir and writes the same two numbers
again: same result. That's what makes at-least-once delivery safe.

## Note on M3's end state
After this handler succeeds the video stays `processing`, because it has not
been processed yet. That's accurate, if unfinished; M4 makes the job end
with `ready`.
