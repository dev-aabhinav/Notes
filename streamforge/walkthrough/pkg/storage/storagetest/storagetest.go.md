# `pkg/storage/storagetest/storagetest.go`

## What this file is for
A test helper: gives each test its own fresh bucket on a real MinIO. The
storage twin of `pkg/store/storetest` (which gives each test its own database).

## Block by block
- `t.Helper()`: failures are reported at the calling test's line.
- No `TEST_S3_ENDPOINT` → `t.Skip`: a developer without MinIO can still run
  the other tests. CI sets it, so in CI these tests always run (I check the
  skip count is 0 before each milestone).
- Bucket name `"test-" + 16 random lower-case characters`. `rand.Text()`
  (Go 1.24+) returns random base32 text from `crypto/rand`. Bucket names must
  be lower-case and 3-63 characters, hence `ToLower` and the slice.
  Random names mean tests running in parallel never share a bucket.
- Buckets are **not** deleted afterwards: S3 refuses to delete a non-empty
  bucket, and emptying it first is extra code for a throwaway container.
  A trade-off I accepted; MinIO in CI disappears with the job.

## What would break if removed
Without per-test buckets, one test's leftover parts could make another's
`ListParts` assertion fail: flaky tests that depend on run order.
