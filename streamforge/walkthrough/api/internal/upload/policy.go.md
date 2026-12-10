# `api/internal/upload/policy.go`

## What this file is for (plain English first)
The rules for what may be uploaded and how a file is cut into parts. Pure
functions: no HTTP, no database, no storage. That makes them trivial to test
(`policy_test.go` runs in milliseconds) and easy to explain.

Film-studio picture: the intake form at the vault. "Is this really a film?
Is it too long? Which shelf? How many reels, of what length?"

## Constants
```go
mib = 1 << 20          // 1,048,576
DefaultPartSize = 8 * mib
MinPartSize = 5 * mib  // S3 rule
MaxParts = 10000       // S3 rule
```
**Go concept: `1 << 20`** is a bit shift: 1 moved left 20 places = 2^20.
A MiB (mebibyte) is 1,048,576 bytes; an MB is 1,000,000. Storage limits use
MiB, which is why the code is careful to say MiB.

Why 8 MiB parts? Trade-off:
- bigger parts → fewer requests (less overhead, fewer signatures);
- smaller parts → less to re-send when a part fails halfway.
8 MiB on a 10 Mbit/s uplink is about 7 s per part: small enough that a drop
costs little, big enough that a 1 GiB file is only 128 parts.

## `allowedTypes`
Maps each MIME type to the extensions allowed with it. **Both must agree**:
`holiday.exe` declared as `video/mp4` is refused. This is only a cheap first
filter: the browser declares the type and could lie. The real check is
`ffprobe` on the actual bytes in the worker (M4).

**Concept: MIME type** (media type): a label like `video/mp4` saying what
kind of data something is. Browsers guess it from the extension, and often
report an empty string for `.mkv`, which is why the frontend picks the type
by extension itself.

## `Limits`, `Request`, `Problem`
- `Limits`: per-file max size and duration (per-user limits live in `store.Quota`).
- `Request`: what the browser declares. `DurationSeconds` is read in the
  browser from the file's metadata (`readDuration` in `uploader.ts`).
- `Problem`: a validation failure with a stable `Code` (like
  `video_too_long`) the frontend can match on, and a human `Message`.
  `func (p *Problem) Error() string` makes it satisfy Go's `error` interface.

## `Validate`, step by step
1. **Filename cleanup.**
   ```go
   name := path.Base(strings.ReplaceAll(strings.TrimSpace(r.Filename), `\`, "/"))
   ```
   Some browsers (old IE, some Windows tools) send a full path like
   `C:\Users\me\clip.mp4`. Replace backslashes with slashes, then
   `path.Base` keeps the last element. `"."`, `"/"`, empty, or over 255
   characters → `invalid_filename`. We never use the name as a storage key,
   but it is displayed back to users, so it should be clean.
   `utf8.RuneCountInString` counts characters, not bytes.
2. **Type + extension** must match an entry in `allowedTypes` (both lower-cased).
3. **Size**: > 0 and ≤ `MaxBytes`.
4. **Duration**: > 0 and ≤ `MaxDurationSeconds`. A missing duration arrives
   as 0 (Go's zero value for an absent JSON field), so it is caught here.
5. **Title**: trimmed; default is the filename without extension; cut to 100
   characters; if still empty (a file literally named `.mp4`), "Untitled video".

Returns the cleaned request, or the first problem found.

## `PlanParts`
```go
partSize = DefaultPartSize
if size > partSize*MaxParts {
    partSize = ceilDiv(ceilDiv(size, MaxParts), mib) * mib
}
return partSize, int(ceilDiv(size, partSize))
```
Normally 8 MiB. A file bigger than 8 MiB × 10,000 (about 78 GiB) would need
more than 10,000 parts, so the part size grows: size ÷ 10,000, rounded **up**
to a whole MiB. Our 1 GiB demo limit never triggers this, but the function is
correct for any size (the test checks a 100 GiB file).

**Concept: ceiling division.** `ceilDiv(a, b) = (a + b - 1) / b` divides and
rounds up using integers only. 20 MiB in 8 MiB parts: (20+8-1)/8 = 3 parts.
Plain `/` would give 2 and lose the last 4 MiB.

## `PartLength`
Part n starts at `(n-1) × partSize`. Every part is `partSize` long except the
last, which holds the remainder. The API uses this to sign the exact length of
each part URL, and `checkParts` uses it to verify what arrived.

## What would break if removed
- Without the extension/type pairing, any file could be declared as a video
  and sit in storage until the worker rejects it.
- Without growing the part size, a huge file would get a plan storage refuses
  (more than 10,000 parts) only after the user had uploaded for an hour.
