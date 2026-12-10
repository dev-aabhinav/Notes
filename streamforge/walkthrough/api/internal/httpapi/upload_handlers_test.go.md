# `api/internal/httpapi/upload_handlers_test.go`

## What this file is for
Drives the real HTTP API (an `httptest.Server`) against real Postgres, Redis
and MinIO, and PUTs bytes to MinIO exactly like a browser would. If these
pass, the protocol works end to end without a browser.

## Helpers
- `uploader(t, e, email, handle)`: signs up and redeems an invite (created
  directly in the store) → a logged-in client allowed to upload.
- `startUpload(size)`: `POST /api/uploads` for `holiday.mp4`.
- `sendParts(up, file, nums...)`: asks the API to sign the parts, then PUTs
  the right slice of `file` to each URL. `nums ...int` is **Go's variadic
  parameter**: any number of ints, seen inside as a slice; `missing...`
  passes a slice as those arguments.
- `complete(videoID)`.

## Tests
| Test | Scenario |
|---|---|
| `TestUploadFlowEndToEnd` | 12 MiB file → 2 parts (8 + 4 MiB), title "holiday"; PUT both; GET lists both; complete → video `queued`, exactly one job, stored object has the right size; completing again → 200 and still one job; nothing left in the active list |
| `TestResumeAfterDrop` | 20 MiB (8+8+4). Send part 1 only; complete → `409 upload_incomplete`; GET says parts 2 and 3 are missing; the upload is in the active list; send them; complete → 200 |
| `TestCompleteRecoversWhenStorageAlreadyAssembled` | assemble in storage directly (simulating a crash after that step), then the API's complete still returns 200 and queues the video |
| `TestAbortUpload` | DELETE → 204, video `abandoned`; signing afterwards → 409; DELETE again → 409 |
| `TestUploadAccessControl` | no invite → 403 `invite_required`; anonymous → 401; another user's upload and a malformed id → 404; signing another user's parts → 404 |
| `TestUploadValidation` | pdf, too big, too long, missing duration → 400 with the right code; second active upload with limit 1 → 409 |

## Why these tests matter
They are the API's contract written as code. `TestResumeAfterDrop` is the
resume algorithm with no browser involved; the Playwright script
(`web/e2e/upload-resume.mjs`) then proves the browser half.
