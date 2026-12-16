# `server/src/lib/imageType.ts`: identify images by their first bytes

## What this file is for

Decides whether an uploaded file really is a JPEG, PNG, GIF or WebP, by looking at the first few
bytes, and returns which one (or `null`).

**Hostel analogy.** A parcel arrives labelled "books". The warden doesn't trust the label (anyone
can write anything on it); he opens the flap and looks. Every image format starts with a fixed
"signature", like a seal that real parcels of that kind always carry.

## Concepts first used here

### Magic numbers (file signatures)
Fixed bytes at the very start of a file format:

| Format | First bytes |
|---|---|
| JPEG | `FF D8 FF` |
| PNG | `89 50 4E 47 0D 0A 1A 0A` (`\x89PNG\r\n\x1a\n`) |
| GIF | ASCII `GIF87a` or `GIF89a` |
| WebP | `RIFF`, 4 bytes of size, then `WEBP` |

### Why not trust the filename or `Content-Type`?
Both are written by the client. An attacker can upload `<script>…</script>` named `photo.png`
with `Content-Type: image/png`. If that were stored and later served from a domain as HTML, it
would run in visitors' browsers (stored XSS). SVG is deliberately **not** accepted: SVG is XML and
can contain scripts.

### `Buffer`
Node's type for raw bytes. `data[0]` is a number 0–255; `subarray(0, 4)` is a view of bytes 0–3
(no copy); `.toString('ascii')` reads bytes as text.

## Block by block

Each check first makes sure the buffer is **long enough** (`data.length >= 8` etc.). Without it, a
2-byte file would be read past its end (`undefined`) and the comparisons would just fail, but the
length check makes the intent explicit and is tested ("truncated PNG").

PNG uses `png.every((byte, i) => data[i] === byte)`: compare 8 bytes in one line.

WebP checks bytes 0–3 and 8–11 and skips 4–7 (the file size, which differs for every file). A WAV
audio file also starts with `RIFF` but has `WAVE` at 8–11: the test checks that it's rejected.

## What this does NOT do
A file can start with a valid PNG signature and then contain garbage. That's acceptable: Cloudinary
decodes it (with `allowed_formats` as a second check) and rejects invalid images, and we never serve
the original bytes ourselves; only Cloudinary's re-encoded output is served.

## Tests (`unit.media.test.ts`, `avatar.test.ts`)
All four signatures recognised; SVG, empty, truncated and WAV rejected; an HTML file named
`photo.png` with `image/png` → `415` and nothing uploaded.
