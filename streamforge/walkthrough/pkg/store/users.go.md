# `pkg/store/users.go`

## What this file is for
Queries on the `users` table: create an account together with its channel,
look a user up by email, and promote a user to admin.

## Block by block

### Specific conflict errors
```go
var (
	ErrEmailTaken  = fmt.Errorf("email %w", ErrConflict)
	ErrHandleTaken = fmt.Errorf("handle %w", ErrConflict)
)
```
Each wraps `ErrConflict` with `%w`, so both `errors.Is(err, ErrEmailTaken)` and
`errors.Is(err, ErrConflict)` are true. Callers can be as specific as they need.

### `User`
```go
type User struct {
	ID           string    `json:"id"`
	PasswordHash string    `json:"-"`
	...
}
```
- `json:"-"` means "never include this field in JSON". The API returns `User`
  values directly in responses, so this tag is what guarantees the password
  hash can **never** leak, even if someone writes `writeJSON(w, 200, user)`
  carelessly. *If removed:* every `/api/me` response would contain the hash.
- `ID string`: Postgres `uuid` scanned into a Go string (pgx converts it to the
  standard `8-4-4-4-12` text form).
- JSON names are camelCase (`canUpload`) because the consumer is JavaScript.

### `userColumns` and `scanUser`
```go
const userColumns = `u.id, u.email, u.password_hash, u.can_upload, u.is_admin, u.created_at`

type rowScanner interface { Scan(dest ...any) error }

func scanUser(row rowScanner) (User, error) { ... }
```
- One column list + one scan function, shared by every query returning a
  user. *Why:* `Scan` assigns columns to variables **by position**. If the
  SELECT list and the Scan arguments drift apart, values land in the wrong
  fields. Keeping both in one place prevents that.
- **Go concept: variadic parameters.** `dest ...any` accepts any number of
  arguments. `any` is an alias for `interface{}`: a value of any type.
- `rowScanner` is a tiny interface satisfied by both `pgx.Row` (from
  `QueryRow`) and `pgx.Rows` (from `Query`), so the same function scans single
  rows and loops.
- `pgx.ErrNoRows` is translated into our `ErrNotFound`, keeping pgx out of the
  callers' vocabulary.
- The `u.` prefix requires queries to alias the table as `u`
  (`FROM users u`, `INSERT INTO users AS u`), which also lets the same list
  work in the sessions JOIN query.

### `CreateUserWithChannel`
```go
err := s.inTx(ctx, func(tx pgx.Tx) error {
	u, err = scanUser(tx.QueryRow(ctx, `INSERT INTO users AS u (email, password_hash) VALUES ($1, $2) RETURNING `+userColumns, ...))
	if isUniqueViolation(err, "users_email_key") { return ErrEmailTaken }
	...
	c, err = scanChannel(tx.QueryRow(ctx, `INSERT INTO channels AS c ... RETURNING `+channelColumns, ...))
	if isUniqueViolation(err, "channels_handle_key") { return ErrHandleTaken }
	return err
})
```
- **SQL concept: `$1, $2` placeholders.** Values are sent separately from the
  SQL text, so user input can never change the query's structure. This is what
  makes **SQL injection** impossible here. Never build SQL by concatenating
  user input. (Concatenating `userColumns`, a constant we wrote, is fine.)
- **SQL concept: `RETURNING`.** The INSERT returns the new row (with
  database-generated `id` and `created_at`) in the same round trip.
- **Why a transaction:** if the handle is taken, the channel insert fails and
  the user insert is rolled back too. *Without it:* a failed signup would leave
  a user with no channel, and retrying with another handle would then fail
  with "email taken". `TestDuplicateEmailAndHandle` checks exactly this.
- `u` and `c` are declared outside the closure and assigned inside it:
  **Go concept: closures** capture variables from the enclosing function.

### `UserByEmail`
One indexed lookup (`users_email_key`). The caller must pass the
already-normalised (lower-case) email.

### `MakeAdmin`
- `tag.RowsAffected() == 0` means no user had that email → `ErrNotFound`.
- Only reachable from the `api make-admin` command, never HTTP. *Why:* an
  endpoint that grants admin is a privilege-escalation risk; requiring database
  access to make the first admin keeps that power with the operator.

## Tests
`TestCreateUserWithChannel`, `TestDuplicateEmailAndHandle` (including the
rollback), `TestDatabaseRejectsBadData`, `TestMakeAdmin` in `store_test.go`.
