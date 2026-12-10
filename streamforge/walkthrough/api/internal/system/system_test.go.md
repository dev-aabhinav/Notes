# `api/internal/system/system_test.go`

## What this file is for (plain English first)
Checks the lobby board is rewritten only when it is stale, and that the
queue gauges read the board correctly and admit it when they can't.

## Block by block
- `fakeSource`: returns set numbers, counts reads, can be made to fail.
- `TestSnapshotsAreCachedForMaxAge`: a fake clock; ten `Get`s inside
  `MaxAge` (ten visitors) read the source once; after moving the clock past `MaxAge` it
  reads again and sees the new numbers; a failing source gives an error,
  not stale data passed off as current.
- `TestQueueCollector`: compares the full exposition text
  (`testutil.CollectAndCompare`) for given stats; with the source failing,
  exactly one series (`up 0`).

## What would break if removed
A cache bug (never refreshing, or querying every call) would go unnoticed.
