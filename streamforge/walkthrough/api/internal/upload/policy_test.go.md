# `api/internal/upload/policy_test.go`

Pure unit tests, no outside systems, so they run in milliseconds.

- `TestValidateAcceptsAndCleans`: a Windows-style path becomes the bare name;
  the type is lower-cased; the default title is the name without extension.
- `TestValidateRejects`: a **table-driven test**: a map from case name to a
  `mutate` function (which breaks one field of a valid request) and the
  expected error code. Cases include `virus.exe` and `a.mov` declared as
  `video/mp4` (extension mismatch). They are run with `t.Run(name, ...)` as **subtests**.
  **Go concept: table-driven tests.** One loop, many cases; adding a case is
  one line, and a failure names the case (`TestValidateRejects/too_long`).
- `TestValidateTitles`: 150 `é` characters (2 bytes each in UTF-8) with
  spaces around them are trimmed and cut to exactly 100 **characters**, not
  100 bytes, so a character is never cut in half; `.mp4` → "Untitled video".
- `TestPlanParts`: 1 byte → 1 part; exactly 8 MiB → 1 part; 8 MiB + 1 byte
  → 2 parts; 100 MiB → 13 parts; 100 GiB → 8 MiB would need 12,800 parts, so
  parts grow to 11 MiB (9,310 parts). Every case also checks the S3 limits.
  Boundaries (exactly at a multiple, one past it) are where off-by-one bugs live.
- `TestPartLength`: full parts, a short last part, and an exact multiple
  (the last part is full, not 0).
