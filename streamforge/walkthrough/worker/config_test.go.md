# `worker/config_test.go`

- `TestConfigDefaults`: concurrency 1, lease 60 s, grace 30 s, 10-minute and
  2160-pixel limits, region `us-east-1`, a non-empty worker id.
- `TestOperatorCommandsNeedOnlyTheDatabase`: `needStorage=false` with only
  `DATABASE_URL` is valid.
- `TestConfigReportsAllErrors`: missing database and storage settings, zero
  concurrency, a 2 s lease, "soon" as a duration and a non-numeric height are
  all reported in one error.

`env(map)` returns a lookup function, so tests never touch the real
environment (same trick as the API's config tests).
