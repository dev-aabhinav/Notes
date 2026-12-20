# `bench/k6/uploads.js`

## What this file is for (plain English first)
A **crowd of directors delivering films at once**. The studio manager
(admin) prints one invitation good for 1,000 people. Each cardboard
director signs up, uses the invitation, books a delivery slot (create
upload), gets signed vault passes for each 8 MiB box (part URLs), carries
three boxes at a time straight into the vault (PUT to storage, as the
browser does), and says "done" (complete), which pins a real job card on
the board. Afterwards the script **times how long the editing room takes to
clear the board**.

```mermaid
sequenceDiagram
  participant S as setup (admin)
  participant U as uploader VU
  participant A as API
  participant O as storage (MinIO)
  S->>A: login, POST /api/admin/invites (maxUses 1000)
  U->>A: signup, redeem invite
  U->>A: POST /api/uploads, POST parts
  U->>O: PUT parts, 3 at a time (http.batch)
  U->>A: POST complete (enqueues transcode)
  Note over S: teardown polls /api/system until due+running+delayed = 0
```

## Concepts introduced here
- **`per-vu-iterations`**: each VU does exactly one upload.
- **`open(path, "b")`** in init code: the clip is read once and shared.
- **`http.batch`**: several requests in parallel from one VU.
- **teardown timing**: `teardown()` runs once after all VUs; the drain time
  is measured there. `/api/system` is cached 5 s, so ±5 s.

## Block by block
- Metrics: `upload_seconds`, `upload_mbit_per_s`, `upload_ok` (threshold:
  must be 100%), `parts_put`, `queue_drain_seconds`.
- `setup()`: admin login (cookie kept by k6's per-VU jar during setup),
  create the invite.
- default function: unique email, handle and fake IP per uploader; the five
  API steps with checks; parts sliced out of the clip by part number.
- `teardown()`: polls once a second, gives up after 29 minutes.

## Tests
It is the test: 10 and 20 uploaders, 1 or 2 job slots, all uploads OK.

## What would break if removed
The upload and processing numbers, and the viewer test (it plays the
videos these uploads create).
