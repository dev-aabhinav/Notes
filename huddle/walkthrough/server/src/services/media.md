# `server/src/services/media/`: image storage and URLs (`types.ts`, `cloudinary.ts`, `index.ts`, `urls.ts`)

## What this folder is for

- **Storing** images: a `MediaStore` interface with `upload` and `destroy`. Production uses
  Cloudinary; tests use a fake in memory.
- **Serving** images: `urls.ts` builds Cloudinary delivery URLs with a resize/format transform
  baked into the URL.

Same pattern as `services/email/` (M1): an interface, a real implementation, a factory, a fake.

**Hostel analogy.** The hostel doesn't keep photos in the office; it sends them to a photo studio
(Cloudinary) and writes only the studio's reference number in the register (`avatarPublicId`).
When someone needs a passport-size copy, they ask the studio for "reference 123, passport size"
and the studio prints it once and keeps copies ready (CDN cache).

## Concepts first used here

### CDN (content delivery network)
Servers around the world that keep copies of files close to users. The first request for a given
URL is resized at Cloudinary and cached; later ones come from the nearest cache.

### Transformations in the URL
`https://res.cloudinary.com/<cloud>/image/upload/c_fill,g_face,w_96,h_96,f_auto,q_auto/<public_id>`

| Part | Meaning |
|---|---|
| `c_fill,w_96,h_96` | crop to exactly 96×96, filling the box |
| `g_face` | centre the crop on a detected face ("gravity") |
| `c_limit,w_1080` | shrink to at most 1080 px wide, never enlarge |
| `f_auto` | serve AVIF/WebP/JPEG, whichever the browser supports best |
| `q_auto` | choose compression that looks the same to the eye |

Delivered images also lose their EXIF metadata, e.g. GPS coordinates from a phone photo.

**Why store the public id, not the URL?** One upload serves many sizes (96 px in a chat list, 320 px on
a profile, 1080 px in the feed). If we later change a size, nothing in the database changes.

**How much smaller?** Not measured yet: the M7 benchmark will compare original vs transformed
bytes on a fixed image set. Don't quote a number before then.

### Callback → Promise
Cloudinary's `upload_stream(options, callback)` reports the result through a callback. We wrap it:
`new Promise((resolve, reject) => { ...callback calls resolve or reject... })`, so the caller can
`await` it like everything else.

### Streams (briefly)
A stream is data delivered in chunks. `upload_stream` returns a writable stream; we already hold
the whole file in a Buffer, so `stream.end(data)` writes it all and closes it.

## File by file

### `types.ts`
`UploadedImage { publicId, bytes, width, height, format }` and `MediaStore { upload, destroy }`.
Services depend only on this interface, never on Cloudinary directly.

### `cloudinary.ts`: `CloudinaryMediaStore`
- Constructor calls `cloudinary.config({ ..., secure: true })` (https URLs).
- `upload`: `resource_type: 'image'`, `folder: 'huddle/avatars'`, `allowed_formats` as a second
  check after our magic bytes. Errors are turned into a plain `Error` (no secrets in the message).
- `destroy(publicId)` with `invalidate: true`: also purge CDN copies so the old image stops being served.

### `index.ts`: `createMediaStore(env)`
Returns `null` unless all three `CLOUDINARY_*` variables are set. The app still runs; upload
routes answer `503 MEDIA_NOT_CONFIGURED`. In production the env check requires them.

### `urls.ts`: `IMAGE_VARIANTS` and `createImageUrls(cloudName)`
- `IMAGE_VARIANTS` names each size once (`avatarSmall`, `avatarLarge`, `thumb`, `feed`, `full`)
  `as const`, so `ImageVariant` is the union of those names and a typo is a compile error.
- `url(publicId, variant)` returns `null` when there's no cloud name or no image.
- `avatar(publicId)` returns `{ small, large }` or `null`.
It's a factory because the cloud name comes from config; tests use cloud `huddle-test`.

## How the avatar upload uses it (`services/users.ts` → `setAvatar`)
1. upload new → 2. save the new id on the user → 3. destroy the old one, best effort.
Order matters: the profile never points at a deleted image. If step 3 fails, we only leak a stored
file (logged as a warning).

## What would break if removed
- The interface: tests would need a real Cloudinary account and network in CI.
- `invalidate: true`: a "deleted" avatar keeps being served from CDN caches for a while.

## Tests (`avatar.test.ts`, `unit.media.test.ts`)
Exact URL for a fake upload; replace destroys the old id; delete destroys and returns `avatar: null`;
`media: null` → 503; URL builder returns `null` without cloud name or id.

---

## Updated in M3
- New variant `story`: `c_limit,w_1080,h_1920,f_auto,q_auto`, fit inside a portrait phone screen,
  never cropped (a story is shown whole).
- `postImage(publicId)` returns `{ thumb, feed, full }`: square grid thumbnail, feed width,
  full-screen viewer. Same image, three URLs; the client picks per screen.
