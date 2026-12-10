# `api/internal/views/views_test.go`

## What this file is for (plain English first)
Puts the usher through every trick: impatient viewers, liars, repeat
viewers, a crowded household, a stolen ticket, two heartbeats at the same
instant, midnight, and a ledger that is temporarily closed.

## Concepts introduced here
- **Real Redis, fake clock**: the script is the thing under test, so it
  runs in the real Redis (`TEST_REDIS_URL`, private key prefix), while time
  is a hand-moved clock: "ten seconds later" is `clk.add(10*time.Second)`.
- **Concurrency test**: 20 goroutines heartbeat the same session at the
  same moment; exactly one may count the view.

## Block by block
| Test | Proves |
|---|---|
| `TestThreshold` | 30 s for long videos, half for short, 30 s if unknown |
| `TestViewCountsOnceAfterRealWatchTime` | not at 10 or 20 s, counted at 30 s, never again in that session; pending = 1 view, 40 s, right day |
| `TestClaimsBeyondTheClockAreNotCredited` | 10 min claimed after 2 s → 4 s; after a 5 min gap at most 60 s |
| `TestSameViewerCountsOncePerDay` | rewatch by the same viewer: watch time but no view; another viewer: a view |
| `TestPerIPCap` | cap 3 → 3 of 5 cookie-less "viewers" from one IP count |
| `TestSessionIsBoundToItsViewerAndVideo` | another viewer, another video, unknown id → `ErrNoSession` |
| `TestRetentionBucketsOncePerSession` | buckets 0, 1, 2 once each; 25 and -1 ignored |
| `TestConcurrentHeartbeatsCountOneView` | 20 parallel beats → 1 view; watch time ≤ 60 s + 19 × slack |
| `TestPopTakesCountsOnceAndRestorePutsThemBack` | second pop empty; restore → identical delta |
| `TestCountsAreFiledUnderTheirDay` | 23:59:55 and 00:00:05 land on different days |
| `TestIPHashIsStableWithinADayOnly` | same IP same day equal, other IP or next day different |
| `TestViewerIDs` | format check rejects odd cookies |
| `TestFlusherKeepsCountsWhenTheDatabaseFails` | failing sink: nothing written, counts restored; then 3 video-days in 2 batches, 3 views |

All run with `-race`.

## What would break if removed
The rules above are exactly the ones an attacker or a bug would break
first; without these tests a regression would show up as wrong numbers
weeks later.
