# `server/src/middleware/upload.ts`: accept exactly one real image

## What this file is for

`singleImage(field, allowed)` returns two middleware functions for an upload route: one parses the
`multipart/form-data` body with **multer** (with hard limits), one checks that a file arrived and
that its bytes really are an allowed image type.

**Hostel analogy.** The parcel counter. Desk 1 weighs the parcel and refuses anything over 5 kg the
moment the scale passes 5, without waiting for the rest to be unloaded. Desk 2 opens the flap to
check it really is what the form says.

## Concepts first used here

### `multipart/form-data`
The body format browsers use for file uploads. The body is split into **parts** separated by a
random boundary string; each part has its own headers (`Content-Disposition: form-data;
name="avatar"; filename="me.png"`) and raw bytes. JSON can't carry raw bytes; you'd have to base64
them, making the body ~33% bigger.

### multer
Express middleware that parses multipart bodies. `.single('avatar')` expects one file in the field
`avatar` and puts it on `req.file` (`{ buffer, size, mimetype, originalname, ... }`).

### Memory storage vs disk storage
`memoryStorage()` keeps the file in a `Buffer`. We forward it straight to Cloudinary, and free
hosts like Render have temporary disks, so writing to disk would add nothing. Memory is safe *only*
because of the size limit (5 MB × a few parallel uploads is fine; unbounded would not be).

### Limits (`fileSize`, `files`, `fields`, `parts`)
multer counts bytes as they stream in and **stops reading** once `fileSize` is exceeded, raising a
`MulterError` with code `LIMIT_FILE_SIZE`. `files: 1`, `fields: 5`, `parts: 10` stop a body made of
thousands of tiny parts (another way to waste memory and CPU).

### Returning an array of middleware
`return [parse, checkType]` and the route spreads it: `...singleImage('avatar', [...])`. Express
runs them in order, same as writing them separately.

## Block by block

### `MAX_IMAGE_BYTES = 5 * 1024 * 1024`
Exported so the test can send exactly one byte more.

### `checkType`
```ts
if (!req.file) throw badRequest('FILE_REQUIRED', ...);
const type = detectImageType(req.file.buffer);
if (!type || !allowed.includes(type)) throw new AppError(415, 'UNSUPPORTED_IMAGE_TYPE', ...);
next();
```
- No file (wrong field name, or a JSON body) → `400 FILE_REQUIRED`.
- Wrong type → **415 Unsupported Media Type**, the HTTP status meant exactly for this.
- Throwing inside synchronous middleware: Express 5 catches it and passes it to the error handler.

Where multer's own errors go: `middleware/errors.ts` turns `LIMIT_FILE_SIZE` into `413
FILE_TOO_LARGE` and other multer errors (unexpected field, too many files) into `400
INVALID_UPLOAD`.

### Order on the route (`routes/users.ts`)
`limits.uploads` → `parse` → `checkType` → handler. The rate limit runs **before** multer, so a
user over their limit is refused before we read 5 MB from them.

## What would break if removed
- `fileSize` limit: one request could make the server buffer gigabytes → out of memory, crash.
- `checkType`: any file goes to Cloudinary (its `allowed_formats` is a second net, but we'd pay for
  the upload and depend on a setting we don't test).

## Tests (`avatar.test.ts`)
Upload works; 5 MB + 1 byte → 413 and nothing uploaded; HTML named `.png` → 415; no file → 400.

---

## Updated in M3: several images per request

- The multer setup moved into `parser(maxFiles)`, and the type check into `assertImage(file,
  allowed)`, shared by both helpers.
- **`optionalImages(field, max, allowed)`** for posts: `multer().array(field, max)` puts 0–4 files
  on `req.files`; each is checked by magic bytes. Files are optional because a text-only post is
  fine, and a JSON request (no multipart) passes through untouched.
- `parts: maxFiles + 5`: room for the files plus a few text fields (`text`, `caption`).
- Memory bound per request: 4 × 5 MB = 20 MB at worst, and the upload limiter caps how often.
