# `pkg/storage/storage.go`

## What this file is for (plain English first)
The vault's front door. Object storage (MinIO on your laptop, Cloudflare R2
in production) is where the actual video files live. This file is the only
place in StreamForge that talks to it. Everything else calls a handful of
small, named methods and never sees the AWS SDK.

Film-studio picture: the director (browser) is delivering a long film in
numbered reels. This file can:
- **open a delivery** (`CreateMultipartUpload`): "reels for film X are coming";
- **write one-time passes** (`PresignUploadPart`): "the holder may drop off
  reel 3, exactly 8,388,608 bytes, in the next 15 minutes";
- **check which reels arrived** (`ListParts`);
- **seal the delivery** (`CompleteMultipartUpload`): splice the reels into one film;
- **cancel it** (`AbortMultipartUpload`): throw away the reels;
- **measure a finished film** (`ObjectSize`).

```mermaid
sequenceDiagram
    participant API
    participant S as Storage
    participant B as Browser
    API->>S: CreateMultipartUpload(key)
    S-->>API: uploadId
    API->>API: PresignUploadPart(n, size) (no network call: pure signing)
    API-->>B: URL
    B->>S: PUT part n (exactly size bytes)
    API->>S: ListParts → CompleteMultipartUpload → HeadObject
```

## New concepts
- **S3 API.** Amazon S3's HTTP API became the industry standard for object
  storage. MinIO and R2 speak it too, so the same code works on all of them.
- **Object, key, bucket.** A bucket is a top-level container; an object is a
  file in it, named by a key like `originals/<id>/source`. There are no real
  folders: the slashes are just part of the name.
- **Multipart upload.** S3's way of uploading one big object as numbered parts
  (1 to 10,000), each at least 5 MiB except the last. Parts can arrive in any
  order, in parallel, and be retried. Nothing is visible until "complete".
- **Presigned URL.** A normal URL with a signature in the query string. The
  signature is an HMAC computed with our secret key over the method, path,
  expiry and chosen headers. Storage recomputes it; if anything differs
  (different size, expired, other part number) it answers 403. The browser
  never sees our secret.
- **AWS SDK for Go v2.** Amazon's official library; `s3.Client` sends real
  requests, `s3.PresignClient` only computes signed URLs (no network).
- **`errors.As`.** Like `errors.Is`, but for error *types*: "is there an error
  of this type anywhere in the wrapped chain? If so, give it to me."

## Block by block

### `Config`
Endpoint, bucket, credentials. `PublicEndpoint` exists because the API and
the browser may reach storage at different addresses: inside Docker the API
uses `http://minio:9000`, but the browser on your machine must use
`http://localhost:9000`. A presigned URL is signed for a specific host, so it
must be signed for the address the **browser** will use.

### `Client`
Two SDK clients: `s3` for real calls (to `Endpoint`) and `presign` (built on
a second client pointing at `PublicEndpoint`). The bucket name is stored once.

### `Part`
What storage reports per part: number, ETag (storage's fingerprint of that
part's bytes, needed by "complete"), size.

### Errors
`ErrNoSuchUpload` and `ErrNotFound` are **our** errors. Callers check
`errors.Is(err, storage.ErrNoSuchUpload)` and never import SDK error types.
This is the point of a wrapper: if we switched SDKs, only this file changes.

### `New`
- `UsePathStyle: true`: URLs look like `http://host/bucket/key`. The other
  style, `http://bucket.host/key`, needs DNS per bucket, which `localhost`
  does not have. *Remove it* and every local request fails to resolve.
- `RequestChecksumCalculationWhenRequired`: since 2025 the SDK adds CRC32
  checksum headers to uploads by default. In a presigned URL that would mean
  the **browser** must send a matching checksum header, which it cannot
  compute without reading the whole part first; some S3-compatible stores
  also reject the new headers. *Remove it* and presigned PUTs start failing
  with signature or checksum errors.
- It does not contact storage: building a client is free; errors surface on
  first use. `Ping` exists for the readiness probe.

### `EnsureBucket`
`HeadBucket` (exists?) then `CreateBucket`. `BucketAlreadyOwnedByYou` means a
parallel caller created it first: fine. Only tests and local setup use this.

### `CreateMultipartUpload`
Returns the upload id. The content type is set here, on the final object, so
later the CDN serves the right `Content-Type`. `%w` wraps the SDK error so the
cause is kept for logs.

### `PresignUploadPart`: the security-critical function
`ContentLength: &size` puts the length **into the signature**. If the browser
sends 101 bytes to a URL signed for 100, storage refuses. That is how the API
enforces the declared file size without the bytes ever passing through it.
`TestSignedContentLengthIsEnforced` proves MinIO really enforces it (I checked
this rather than assuming it). *Remove `ContentLength`* and a user who
declared a 10 MB file could upload 10 GB, defeating every quota.

`s3.WithPresignExpires(ttl)`: the URL dies after `ttl` (15 minutes in the API).
A leaked URL is useless soon after, and it only works for that one part.

### `ListParts`
Uses a **paginator**: S3 returns at most 1,000 parts per response, and a
10,000-part upload needs 10 pages. `HasMorePages`/`NextPage` loop until done.
*Without pagination,* a file with more than 1,000 parts would look incomplete
forever. The results come back in part-number order (S3 guarantees this),
which the API's `checkParts` relies on.

### `CompleteMultipartUpload`
Converts our `Part`s into the SDK's `CompletedPart`s (number + ETag) and asks
storage to stitch them. After this, the upload id stops existing.

### `AbortMultipartUpload`
Deletes all uploaded parts. **Idempotent:** aborting something already gone
returns nil. That matters because the sweeper and the user may both abort the
same upload; neither should get an error for it. `TestAbort` aborts twice.

### `ObjectSize`
A `HEAD` request: metadata only, no download. Used to prove the assembled
object has exactly the declared size.

### `mapNoSuchUpload`
The SDK only has a typed `NoSuchUpload` error for some operations, not
`ListParts`. Every S3-compatible server sends the same **error code string**
though, so we match `smithy.APIError.ErrorCode() == "NoSuchUpload"`. (Smithy
is the code generator AWS uses for its SDKs; `APIError` is the interface every
service error implements.) I found this by testing: matching the typed error
silently missed the `ListParts` case.

## Edge cases and tests (`storage_test.go`)
- Full flow with a 5 MiB part and a tiny last part; after complete, the
  upload id is gone (`ErrNoSuchUpload`).
- Signed length: 101 bytes rejected, exactly 100 accepted.
- Expired URL → 403 (TTL 1 s, sleep 2 s: presign TTLs are whole seconds).
- Abort twice; HEAD of a missing object → `ErrNotFound`.

## What I would say in an interview
"Storage is behind a tiny wrapper with six methods. The key line is signing
`Content-Length` into each part URL: the browser talks straight to R2, but
it can only send exactly the bytes I authorised."

## M3 changes
- **`Download(ctx, key, path)`**: `GetObject` streamed into a file with
  `io.Copy`, so a 1 GB original never sits in memory. FFmpeg needs a real
  file because it seeks around in it (MP4 files often keep their index at
  the end). Returns bytes written, which the handler compares with the
  recorded size. `NoSuchKey` → `ErrNotFound`. The file's `Close` error is
  checked: on some filesystems a failed close means data never reached the
  disk.
- **`Put(ctx, key, body, contentType)`**: a single-request upload for small
  objects. Tests use it now; M4 will use it for playlists and thumbnails.
  `io.ReadSeeker` because the SDK must read the body to sign it and then
  rewind it to send it.

## M4 changes
- `PutFile(ctx, key, path, contentType, cacheControl)`: opens the local file
  and `PutObject`s it with `ContentType` and `CacheControl`. An `*os.File`
  is an `io.ReadSeeker`, which the SDK needs to compute the request
  signature over the body and know its length. The file is closed with
  `defer`. Used for every transcoding output.
- `Head(ctx, key)`: `HeadObject` returns size, Content-Type and
  Cache-Control without downloading. Used by tests to verify uploads.
  `aws.ToInt64` / `aws.ToString` turn the SDK's pointer fields into values
  (nil → zero value).

## M8 changes
- `newS3(endpoint, traced)`: the main client gets
  `otelaws.AppendMiddlewares`, so every storage call (GetObject,
  PutObject, CompleteMultipartUpload...) is a span in the current trace.
  That is where "upload took 36 ms" becomes "28 PutObjects of about 1 ms".
- The **presign client is not traced**: presigning is a local signature
  calculation and sends no request, so there is nothing to time.
- Concept: **SDK middleware**: the AWS SDK runs each call through a stack
  of steps; otelaws adds one that opens and closes a span.
