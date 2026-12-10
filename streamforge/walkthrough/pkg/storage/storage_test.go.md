# `pkg/storage/storage_test.go`

## What this file is for
Proves the storage wrapper against a **real** MinIO, not a mock. A mock would
happily "enforce" a signed length that the real server ignores; the whole
upload security story depends on what the real server does.

## Helpers
`put(t, url, body)` sends an HTTP PUT with Go's standard client, exactly like
the browser's XHR would, and returns the status code.

## The four tests
1. **`TestMultipartUploadEndToEnd`**: create → presign two parts (5 MiB of
   `'a'` and a short last part) → PUT both → `ListParts` (2 parts, sizes and
   numbers right) → complete → `ObjectSize` equals the sum → `ListParts` again
   gives `ErrNoSuchUpload` (the upload id is consumed by completion).
2. **`TestSignedContentLengthIsEnforced`**: the security property. URL signed
   for 100 bytes: 101 bytes must fail, exactly 100 must succeed. Testing both
   directions matters: a test that only checks the failure would pass even if
   every PUT failed.
3. **`TestExpiredURLIsRejected`**: 1 s TTL, wait 2 s, expect 403. This is the
   only test with a sleep; 2 s is the minimum because expiry has 1-second
   granularity. Deterministic because the margin is a full second.
4. **`TestAbort`**: abort removes parts; aborting again is fine; a missing
   object maps to `ErrNotFound`.

## Concept: integration test vs unit test
A unit test checks one function with no outside systems (like `policy_test.go`).
An integration test checks our code together with a real dependency. They are
slower (these take about 3 s in total), so I only use them where the real
behaviour is the point.

## M4 changes
`TestPutFileSetsHeaders`: uploads a 1880-byte file (ten 188-byte TS
packets' worth of `0x47`, the TS sync byte, though content doesn't matter)
and checks `Head` returns the size, type and cache header; a missing local
file is an error.
