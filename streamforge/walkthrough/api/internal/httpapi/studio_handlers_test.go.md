# `api/internal/httpapi/studio_handlers_test.go`

## What this file is for (plain English first)
Checks the director's private office keeps its door shut and its secrets
in: strangers get "no such film", nobody sees the editors' raw notes, and
edits are validated.

## Block by block
- `TestStudioListAndPipeline`:
  1. Anonymous `GET /api/me/videos` → 401.
  2. The owner's list has the uploading video, no job, no poster.
  3. Pipeline: owner 200 with the upload size and `serverTime`; Bob → 404;
     anonymous → 401.
  4. The test fakes a failed attempt: video `queued`, a job with
     `attempts = 1`, `run_at` 30 s ahead, and `last_error` containing
     `"secret path"`. The raw response body must **not** contain "secret
     path"; `job.retryAt` must be set and the progress passed through.
- `TestUpdateVideoDetails`: owner edit with spaces → title trimmed; the
  watch endpoint shows the new title and multi-line description. Table of
  rejections: other user 404, anonymous 401, blank title 400, 101 "é"
  characters 400 (proves counting is by character), 5001-char description
  400, unknown field `status` 400 (you cannot sneak a status change in).

## What would break if removed
The leak check is the important one: it fails if any future change
serialises `last_error`.
