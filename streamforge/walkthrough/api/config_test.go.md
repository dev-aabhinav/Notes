# `api/config_test.go`

`env(map)` turns a map into a `getenv` function: **Go concept: closures** (the
returned function remembers `m`). Three tests: defaults, every error reported
at once (`strings.Contains` on the joined message for each variable name), and
overrides. No real environment variables are touched.

## M2 changes
A `required()` helper returns the minimal valid environment (database,
Redis and the four required S3 variables), so each test only states what it
changes. The defaults test now also checks the storage and upload defaults;
the "all errors" test checks that missing `S3_ENDPOINT`/`S3_BUCKET`, a zero
`MAX_UPLOAD_BYTES` and a non-duration `UPLOAD_STALE_AFTER` ("soon") are all
reported in one error; the overrides test sets `S3_PUBLIC_ENDPOINT` and
`MAX_ACTIVE_UPLOADS`.
