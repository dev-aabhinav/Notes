# `api/internal/httpapi/observe_test.go`

## What this file is for (plain English first)
Checks the front desk reads the **"REHEARSAL" ticket stub** correctly:
no header means a normal visitor; a header is copied; a very long header
is cut to 64 bytes so nobody can stuff the logs.

## Concepts introduced here
- **Bounding untrusted input** before logging it: any client can send any
  header, so its length is capped.

## Block by block
`TestLoadTestRun`: three cases through `loadTestRun(r)`.

## What would break if removed
The cap could be lost unnoticed, letting one request write a huge log line.
