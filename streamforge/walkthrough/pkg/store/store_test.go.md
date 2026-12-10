# `pkg/store/store_test.go`

Integration tests for the store against real Postgres (via `storetest`).

- `package store_test`: an **external test package**. The tests can only use
  exported names, exactly like the API does, so they test the public contract.
- `var ctx = context.Background()`: shared by all tests for brevity.
- `newUser` helper with `t.Helper()` keeps each test focused on its scenario.

| Test | What it proves |
|---|---|
| `TestMigrateIsIdempotent` | Running migrations twice is a no-op. |
| `TestCreateUserWithChannel` | User and channel are linked; defaults (`canUpload=false`). |
| `TestDuplicateEmailAndHandle` | Correct specific error for each conflict, and the **rollback**: a failed channel insert leaves no orphan user. |
| `TestDatabaseRejectsBadData` | CHECK constraints catch upper-case email and bad handles even if the API skipped validation. Uses **table-driven subtests** (`t.Run`). |
| `TestSessions` | Live session works, expired does not, cleanup deletes exactly 1, deleting twice is fine. |
| `TestChannels` | Update, lookup by handle, unknown handle → `ErrNotFound`, empty video list is `[]` not `nil`. |
| `TestMakeAdmin` | Promotion sets both flags; unknown email → `ErrNotFound`. |
| `TestInviteLifecycle` | Redeem grants upload; used-up, expired, revoked and unknown codes all give `ErrInviteInvalid`; revoking twice → not found. |
| `TestRedeemSameCodeTwiceDoesNotBurnASlot` | Failed second redemption rolls back the `uses` increment. |
| `TestConcurrentRedemptionsRespectMaxUses` | 20 goroutines, 5 slots → exactly 5 successes. |

## Go concurrency used in the race test (first appearance)
```go
var wg sync.WaitGroup
var mu sync.Mutex
for _, u := range users {
	wg.Add(1)
	go func() {
		defer wg.Done()
		err := s.RedeemInvite(ctx, "RACE", u.ID)
		if err == nil { mu.Lock(); ok++; mu.Unlock() }
	}()
}
wg.Wait()
```
- `sync.WaitGroup`: a counter; `Add(1)` per goroutine, `Done()` when each
  finishes, `Wait()` blocks until it reaches zero.
- `sync.Mutex`: only one goroutine at a time between `Lock` and `Unlock`.
  `ok++` from 20 goroutines without it is a **data race** (`-race` would flag it
  and the count could be wrong).
- `for i := range n` (Go 1.22+): loop `i` from 0 to n-1. Also since Go 1.22,
  each loop iteration has its own `u`, so the goroutine captures the right user.
- `t.Errorf` (not `Fatalf`) inside goroutines: `Fatal` must only be called from
  the test's own goroutine.

## M4 changes
`TestCheckSchema`: a freshly migrated database passes; after deleting the
newest row from `goose_db_version` (goose's record of applied migrations),
`CheckSchema` returns `ErrSchemaBehind`.

## M6 changes
The channel test calls `ChannelVideos(ctx, channelID, nil, 10)` (first
page) instead of the removed `ListChannelVideos`.

## M8 changes
- `TestSpanName`: a table of statements and expected names, including a
  CTE that starts with `WITH` (named after its UPDATE), multi-line SELECTs,
  `BEGIN` and an empty string ("query").
