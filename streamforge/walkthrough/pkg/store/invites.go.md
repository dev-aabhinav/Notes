# `pkg/store/invites.go`

## What this file is for
Invite codes (ADR 0019): create, list, revoke, and the important one,
**redeem**, which must be correct under concurrency.

## Errors
- `ErrInviteInvalid`: one error for unknown, expired, revoked or used up.
  The API returns the same message for all of them so nobody can probe which
  codes exist (an *oracle* would leak information).
- `ErrAlreadyRedeemed` wraps `ErrConflict`.

## `Invite` fields
- `CreatedBy *string`, `RevokedAt *time.Time`: **Go concept: pointers for
  nullable columns.** A Go `string` cannot be "nothing"; a `*string` can be
  `nil`, which pgx uses for SQL `NULL`, and JSON encodes as `null`.

## `ListInvites`
```go
rows, err := s.pool.Query(ctx, ...)
defer rows.Close()
invites := []Invite{}
for rows.Next() { ... }
return invites, rows.Err()
```
- The standard pgx loop: `Next` advances, `Scan` reads, `Close` returns the
  connection to the pool (deferred so it happens on every path).
- `rows.Err()` after the loop: `Next` returns false both at the end **and** on
  an error mid-stream (e.g. connection dropped). *Without checking `Err`,* a
  half-read list would be returned as if complete.
- `[]Invite{}` instead of `var invites []Invite`: a nil slice encodes to JSON
  `null`, an empty slice to `[]`. The frontend can always `.map()` over `[]`.

## `RevokeInvite`
`WHERE code = $1 AND revoked_at IS NULL`: revoking twice affects 0 rows the
second time → `ErrNotFound`. Users who already redeemed keep their permission.

## `RedeemInvite`: the concurrency-critical function
```sql
-- inside one transaction:
UPDATE invite_codes SET uses = uses + 1
WHERE code = $1 AND revoked_at IS NULL AND expires_at > now() AND uses < max_uses;
INSERT INTO invite_redemptions (code, user_id) VALUES ($1, $2);
UPDATE users SET can_upload = true WHERE id = $1;
```
**The race it prevents.** A code has 1 slot left; two users redeem at the same
instant. A naive "SELECT uses, check in Go, then UPDATE" lets both read
`uses = 4 < 5` and both succeed: 6 uses of a 5-use code.

**Why this version is safe.** An `UPDATE` takes a **row lock**. The second
transaction's UPDATE waits for the first to commit, then Postgres
**re-evaluates the WHERE clause on the new row version** (`uses` is now 5),
the condition is false, 0 rows are affected, and we return `ErrInviteInvalid`.
The check and the increment are one atomic statement. The table's
`CHECK (uses <= max_uses)` is a second, independent guard.

Analogy: two people reaching for the last ticket at the counter; the clerk
serves one at a time and re-checks the stock before each sale.

**Order of statements matters:** the UPDATE comes first, so the lock is taken
before anything else. If the redemption INSERT then fails (the same user
already redeemed this code), returning an error makes `inTx` roll back, which
also undoes `uses + 1`. `TestRedeemSameCodeTwiceDoesNotBurnASlot` proves the
count stays at 1.

**Proof under load:** `TestConcurrentRedemptionsRespectMaxUses` starts 20
goroutines redeeming a 5-use code simultaneously; exactly 5 succeed, every
run, with the race detector on.
