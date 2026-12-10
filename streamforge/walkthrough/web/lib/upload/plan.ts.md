# `web/lib/upload/plan.ts`

## What this file is for
Pure helper functions for the uploader: part arithmetic, which parts are
missing, retry delays, file fingerprints, byte formatting, and client-side
checks. "Pure" means: same input → same output, no browser APIs, no network.
So they are unit tested with Vitest in milliseconds (`plan.test.ts`).

## Functions
- **`partLength(n, partSize, total)`**: `min(partSize, total - (n-1)*partSize)`.
  Mirrors Go's `upload.PartLength`. Must agree with the server **exactly**,
  because the server signs that exact length into the URL: one byte off and
  storage rejects the PUT.
- **`partRange(n, ...)`**: `[start, end)`: the half-open byte range of part n.
  Half-open (end excluded) is what `File.slice(start, end)` expects.
- **`missingParts(partCount, uploaded)`**: numbers 1..N not in `uploaded`.
  A `Set` gives O(1) lookups. This is the resume algorithm in one line:
  "what does storage have? send everything else".
- **`backoffDelay(attempt, random)`**: exponential backoff with full jitter:
  - cap = 1 s, 2 s, 4 s, 8 s ... up to 30 s (`1000 * 2 ** (attempt - 1)`);
  - delay = random number between 0 and cap.

  **Concept: exponential backoff.** After a failure, wait longer each time,
  so a struggling server gets breathing room.
  **Concept: jitter.** If a storage blip fails 1,000 uploads at the same
  moment, plain backoff makes all 1,000 retry at exactly 1 s, then exactly
  2 s: synchronized waves (a "thundering herd"). Random delays spread them
  out. "Full jitter" (random between 0 and cap) is the variant AWS's
  architecture blog found works best.
  `random` is a parameter defaulting to `Math.random` so tests can pass a
  fixed function and get deterministic results (**dependency injection** in
  its simplest form).
- **`fileFingerprint(file)`**: `sf-upload:name:size:lastModified`. Identifies
  "the same file" across page reloads without reading its bytes (hashing a
  1 GB file would take many seconds). Not collision-proof (a different file
  with the same name, size and timestamp would match), but then the server's
  checks would still catch a mismatch in size.
- **`formatBytes`**: 1536 → "1.5 KB" (binary units, 1024).
- **`contentTypeFor(name)`**: MIME type from the extension; `null` if not
  allowed. Mirrors the server's list. Browsers often report `""` for `.mkv`,
  so we do not trust `file.type`.
- **`checkFile(file, duration, limits)`**: the same checks the server does,
  for instant feedback. **The server re-checks everything**: client-side
  validation is for user experience, never for security, because anyone can
  call the API directly.
  `!(durationSeconds > 0)` is true for `NaN` too (any comparison with NaN is
  false), which is what we get when the duration could not be read.
