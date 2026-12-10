# `api/internal/httpapi/upload_handlers.go`

## What this file is for (plain English first)
The six upload endpoints. They glue together the rules (`upload` package),
the database (`store`) and storage (`ObjectStore`). The API never touches
video bytes: it only hands out permission slips and checks results.

Film-studio picture: the front desk. The director says "I'm delivering a
60-second film in 8 reels". The desk opens a delivery at the vault, hands out
passes for the reels, and when the director says "done", **the desk walks to
the vault and counts the reels itself** before telling the editing room.

```mermaid
stateDiagram-v2
    [*] --> active: POST /uploads
    active --> active: POST /parts (touch)
    active --> completed: POST /complete (all parts verified)
    active --> aborted: DELETE
    active --> expired: sweeper (24 h idle)
    completed --> [*]
```

## Response types
- `uploadResponse` **embeds** `store.Upload` and adds `UploadedParts`.
  **Go concept: struct embedding.** Writing a type name without a field name
  inside a struct "promotes" its fields: `uploadResponse` has `VideoID`,
  `Title`... directly, and `encoding/json` writes them at the top level of the
  JSON object, next to `uploadedParts`. The `json:"-"` tags on the store type
  still apply, so internal fields stay hidden.
- `uploadedPart`: number and size only. The ETag is not sent: the browser
  does not need it (the server lists parts itself on complete).

## `handleCreateUpload` (POST /api/uploads)
1. `decodeJSON` (M1: JSON content type, size limit, unknown fields rejected).
2. `upload.Validate` → `400` with the problem's code.
3. `upload.PlanParts`.
4. `s.store.CreateUpload(..., func(_, key string) (string, error) {...})`:
   the closure starts the storage upload **and remembers** `storageID` and
   `storageKey` in variables outside it.
   **Go concept: closures.** A function literal can read and write variables
   of the function it is written in. That is how we learn the storage id even
   if the transaction later fails and `CreateUpload` returns only an error.
5. If there was an error **and** storage had already started an upload, abort
   it, with a **fresh** context:
   ```go
   ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
   ```
   Why not `r.Context()`? If the error was "client disconnected", the request
   context is already cancelled, and the abort would fail instantly. A new
   context with its own 10 s deadline lets cleanup finish. `_ =` ignores the
   error on purpose: storage expiry is the backstop.
6. Map quota errors: `409 too_many_uploads` (conflict with your other
   uploads: finish or cancel one), `403 video_quota`, `403 storage_quota`.
7. `201 Created` with an empty `uploadedParts`.

## `handleListUploads`
The user's active uploads, so the studio can list "unfinished uploads".

## `loadUpload`: shared by the four `{videoID}` endpoints
- `UploadForUser` checks ownership in SQL: someone else's upload is `404`.
- A malformed UUID makes Postgres error with SQLSTATE `22P02`
  (`isInvalidUUID` in `respond.go`). From the user's view that is also "not
  found", so it maps to `404` instead of a `500`.
Why `404` and not `403` for someone else's upload? `403` would confirm the id
exists. `404` reveals nothing (`TestUploadAccessControl`).

## `handleGetUpload` (GET /api/uploads/{id}): the heart of resume
Returns the upload plus `uploadedParts` from **storage's** `ListParts`. The
browser uploads only parts missing from this list. If storage says
`NoSuchUpload` (expired there), the list is just empty. Only asked for active
uploads: a completed upload has no parts any more.

## `handleSignParts` (POST /api/uploads/{id}/parts)
- Must be active (`409 upload_not_active`).
- 1 to 100 part numbers per request (`maxPartsPerRequest`): bounds the work
  and response size of one request.
- Each number must be in `1..PartCount`; duplicates are signed once (a
  `map[int]bool` as a set: **Go has no set type**, a map to bool is the idiom).
- `upload.PartLength` gives the exact size to sign. The response includes
  `size` so the browser sends exactly that.
- `TouchUpload`: signing is proof of life; it pushes back the sweeper.
- `expiresAt` tells the client when the URLs die (the client re-signs on
  every retry anyway).

## `handleCompleteUpload` (POST /api/uploads/{id}/complete)
The most careful handler. In order:
1. Already `completed` → answer `200 queued` again. **Idempotent**: if the
   browser's first complete succeeded but the response was lost (network
   drop), the retry must not fail.
2. Not active (aborted/expired) → `409`.
3. Body must be `{}` (still JSON, for the CSRF rule from M1).
4. `ListParts` from storage. Three outcomes:
   - **`ErrNoSuchUpload`**: storage forgot the upload. Either a previous
     complete call assembled the object and then crashed before the database
     update (recoverable), or it truly expired. Tell them apart by checking
     the object: exists with exactly the declared size → carry on; otherwise
     `409 upload_gone`. `TestCompleteRecoversWhenStorageAlreadyAssembled`
     simulates the crash.
   - **other error** → `500`.
   - **parts listed** → `checkParts`: exactly parts 1..N, each with its
     planned size, else `409 upload_incomplete` with a reason. Then
     `CompleteMultipartUpload`, then `ObjectSize` must equal the declared size
     ("belt and braces": should be guaranteed by the signed lengths, checked anyway).
5. `store.CompleteUpload`: one transaction (upload completed, video queued,
   job inserted with its idempotency key). `ErrUploadNotActive` here means a
   concurrent complete won the race: still a success for this caller.
6. `200 {"videoId", "status": "queued"}`.

**Why not trust the client's part list?** A buggy or malicious client could
list parts that never arrived, skip some, or include extra ones. Storage is
the source of truth; asking it costs one request per upload.

## `checkParts`
Relies on `ListParts` returning parts sorted by number (S3 guarantees it).
`parts[i]` must be part `i+1`; a gap shows up as a number mismatch, a
missing tail as a short list.

## `handleAbortUpload` (DELETE /api/uploads/{id})
Storage abort first (frees the bytes), then `EndUpload("aborted")`, then
`204 No Content`. A second abort → `409`. Same "storage first" reasoning as
the sweeper.

## What would break if removed
- The fresh-context abort: a client that disconnects mid-create leaves an
  orphan storage upload until storage expiry (24 h of wasted space).
- The `completed` early return: a lost response turns into a user-visible
  "upload not active" error even though everything worked.
- The `NoSuchUpload` recovery: a crash at the wrong moment leaves the video
  stuck in `uploading` forever, with the file sitting in storage.
