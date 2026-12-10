# M2 summary: resumable uploads straight to storage

## What was built and why
In film-studio terms: the director (browser) now delivers the film to the
vault (object storage) in numbered reels (parts), each with a one-time pass
from the front desk (API). If the road closes, the courier waits, asks the
vault which reels arrived, and carries only the rest. When every reel is in,
the desk counts them itself, seals the delivery, and pins a card on the
editing room's to-do board (a `transcode` job) in the same motion.

```mermaid
flowchart LR
    B[Browser uploader] -- 1. declare file --> A[Go API]
    A -- quota check under row lock --> P[(Postgres)]
    A -- CreateMultipartUpload --> S[(MinIO / R2)]
    B -- 2. ask for part URLs --> A
    B == 3. PUT parts directly, 3 at a time ==> S
    B -- 4. complete --> A
    A -- ListParts, Complete, HeadObject --> S
    A -- one tx: completed + queued + job --> P
```

Built:
- **Storage package** (`pkg/storage`): six operations over the AWS SDK; part
  URLs sign the exact `Content-Length`.
- **Database**: `uploads` table, `videos.source_key`; quota checks under
  `SELECT ... FOR UPDATE`; completion marks the video `queued` and inserts the
  transcode job (idempotency key `transcode:<id>`) in one transaction.
- **Rules** (`api/internal/upload`): type/extension/size/duration validation,
  part planning (8 MiB, growing to stay ≤ 10,000 parts), and the stale-upload
  sweeper (24 h idle → aborted in storage, then expired).
- **API**: create, list, get (with the parts storage holds), sign parts,
  complete (server lists parts itself; recovers if storage already
  assembled), abort.
- **Frontend**: login, signup, invite redemption, upload studio with
  drag-and-drop, progress, speed and time left, pause/resume/cancel, and
  automatic resume after a network drop or page reload.
- **Tests**: Go unit and integration tests against real Postgres, Redis and
  MinIO (now in CI); Vitest unit tests (in CI); a Playwright end-to-end test
  that cuts the network mid-upload (run by hand, recorded in
  `bench/results/`).
- **Docs**: API.md upload section, ADR 0022 (protocol details), ADR 0008
  amended, ARCHITECTURE "Life of an upload" (built) and schema.

## Problems hit and how they were solved
- **The SDK has no typed `NoSuchUpload` for ListParts** → match the S3 error
  code string via `smithy.APIError`.
- **MinIO returned nothing when listing multipart uploads by prefix** → no
  orphan listing; rely on storage's own expiry of incomplete uploads.
- **SQL type error 42P08 on `'transcode:' || $1`** → build the key in Go.
- **The first e2e "pass" proved nothing**: a 3-part file was entirely in
  flight before the cut. Noticed from impossible timings. Now the script
  needs > 3 parts and asserts storage is missing parts at the cut.
- **Real uploader bug found by e2e**: resuming only on the `online` event
  could wait forever if the first resume attempt failed. Added a 15 s retry
  while offline.
- **A stale Next.js server from M1 held port 3000** → stopped it, restarted
  the new build.
- **gofmt** caught an unformatted test file before pushing (CI would have failed).

## Verified results (run in this milestone)
- `go test -race -count=1 ./...` with all `TEST_*` variables: every package
  passes, 0 skipped; golangci-lint 0 issues; gofmt clean.
- Vitest: 8 tests pass. ESLint, `tsc --noEmit`, `next build` pass.
- `TestSignedContentLengthIsEnforced`: MinIO rejects 101 bytes on a URL
  signed for 100, accepts exactly 100.
- `TestConcurrentCreatesRespectActiveLimit`: 10 concurrent creates with
  limit 1 → exactly 1 succeeds.
- E2E (`bench/results/2026-12-10-m2-upload-resume-e2e.md`, throttled to
  2 MiB/s, so **not** a speed measurement): 60,770,770-byte generated video,
  8 parts; at the cut storage held 3 of 8; after reconnect exactly 5 part
  uploads; the stored object's SHA-256 equals the source file's; video
  `queued` with one `transcode` job.
- CI green on the M2 push (Go job with MinIO, web job with Vitest).

Not measured yet: real upload throughput, API latency under load (M9).

## Key decisions and trade-offs
| Decision | Trade-off |
|---|---|
| Server lists parts on complete | One extra request per upload; in exchange the client cannot lie about parts and storage CORS needn't expose ETag |
| Signed Content-Length | The browser must send exactly the planned size per part; a wrong plan fails loudly |
| Storage call inside the DB transaction | Holds a connection a few ms longer; in exchange no video row ever exists without a storage upload |
| Quota under user-row lock | Serialises one user's creates (rare, cheap); different users never wait |
| Resume = start | One code path to test; needs one GET per (re)start |
| 8 MiB parts, 3 in flight | Balance between request overhead and re-sent bytes after a drop |
| Fingerprint in localStorage | Resume works only in the same browser; the studio lists unfinished uploads so the user can re-pick the file |
| Orphans left to storage expiry | Simpler sweeper; orphans live up to 24 h |
| E2E not in CI yet | Needs the whole stack; added when deployment CI exists (M11) |

## How to run it
```bash
cd streamforge
make up && make migrate
make test                                   # Go tests incl. storage (TEST_S3_* in .env)
make api                                    # terminal 1, :8080
cd web && npm install && npm run dev        # terminal 2, :3000
# sign up at http://localhost:3000/signup, then:
go run ./api make-admin you@example.com
# open http://localhost:3000/studio and drop a video
```
Make a test video (no real footage):
```bash
ffmpeg -f lavfi -i testsrc2=size=1280x720:rate=30 -t 60 -c:v libx264 -preset ultrafast -b:v 8M sample-60s.mp4
```
E2E: `cd web && npm run build && npx next start`, then
`node e2e/upload-resume.mjs sample-60s.mp4 <path to built api binary>`.

## 10 interview questions (with model answers)

**1. Why upload straight to storage instead of through your API?**
The bytes would cross my server twice, tie up its bandwidth, memory and
connections, and a deploy would cut off every upload in progress. With
presigned URLs the API only authorises; storage does the heavy lifting and
scales on its own.

**2. How does resume work?**
The file is a multipart upload of fixed-size parts. Every start, including a
resume, asks the API which parts storage already holds (`ListParts`) and
uploads only the missing ones. The browser remembers the upload id in
localStorage keyed by name, size and modified time, so it works after a
reload too.

**3. The browser talks to storage directly. How do you stop someone uploading
10 GB after declaring 10 MB?**
Each part URL signs the exact Content-Length, so storage refuses any other
size; part sizes are derived from the declared total. On complete, the server
checks every part's size and the final object's size. I tested that MinIO
enforces the signed length rather than assuming it.

**4. Why doesn't `complete` accept a part list from the client?**
The client could list parts that never arrived or omit some. Storage is the
source of truth: the server calls ListParts, checks parts 1..N with the
planned sizes, then completes. It also means I don't need CORS to expose ETag.

**5. Two requests from the same user arrive at once and the limit is one
active upload. What happens?**
Creating an upload starts with `SELECT ... FOR UPDATE` on the user's row, so
the second transaction waits until the first commits, then counts again and
sees the new upload. A test runs 10 concurrent creates and exactly one wins.
I lock the user row because the upload rows I'd want to count may not exist yet.

**6. What happens if the process crashes between assembling the object and
updating the database?**
The video stays `uploading` and storage has the object but no longer knows
the upload id. When the client retries complete, ListParts returns
NoSuchUpload; the API then checks the object exists with exactly the declared
size and, if so, finishes the database step. A test simulates exactly this.

**7. How do you make sure a completed upload gets processed exactly once?**
Marking the upload completed, the video queued, and inserting the job happen
in one Postgres transaction, so there's never a queued video without a job.
The job has a unique idempotency key `transcode:<videoId>` with
`ON CONFLICT DO NOTHING`, so retries can't create a second job. (Exactly-once
*execution* is the worker's problem in M3: at-least-once delivery plus
idempotent jobs.)

**8. What about uploads people abandon?**
A sweeper aborts uploads idle for 24 h: storage first, then the row, so a
storage failure leaves the row active for the next sweep. Uploads that never
got a row are removed by storage's own lifecycle expiry. Abandoned videos stop
counting against the quota.

**9. How does the client handle flaky networks?**
Three parts in flight. Each part retries up to 5 times with exponential
backoff and full jitter, re-signing its URL each attempt (so an expired URL
isn't a problem). Client errors from the API stop immediately. After 5
failures the upload goes "offline" and resumes on the browser's online event
or every 15 s. A generation counter makes pause and cancel safe because you
can't kill a JavaScript promise.

**10. How did you test it?**
Unit tests for pure logic in Go and TypeScript; integration tests against
real Postgres and MinIO, including the security property and the crash
recovery; and a Playwright test that throttles a real browser, cuts the
network mid-upload and checks storage was missing parts, that exactly those
parts were re-sent, and that the stored file is byte-identical. My first
version of that test passed without testing anything, which taught me to
check a test can fail.

## 5 teach-back questions for you (answer in chat)
1. In your own words, explain what a presigned URL is and why signing the
   Content-Length matters. What could a user do if we removed it?
2. Walk through what happens, step by step, when the Wi-Fi drops at 40% and
   comes back two minutes later. Which component notices, what does it do,
   and how does it know which parts to send?
3. Why does `CreateUpload` lock the **user** row with `FOR UPDATE`? Describe
   the bug that would happen without it, with two requests.
4. `complete` is called, storage assembles the file, and the server crashes
   before updating Postgres. What does the system look like now, and what
   happens when the browser retries?
5. The sweeper aborts in storage first and updates the database second. Why
   that order, and what goes wrong with the opposite order?
