# `pkg/store/store.go`

## What this file is for
The core of the **store** package, StreamForge's only gateway to Postgres.
Every SQL statement in the project lives in `pkg/store` (ADR 0020). This file
holds: connecting, the shared error values, migrations, a transaction helper,
and Postgres error detection. The per-table files (`users.go`, ...) add queries.

Both the API and (from M3) the worker import it, which is why it is in `pkg/`.

## Block by block

### Embedding the migrations
```go
//go:embed migrations/*.sql
var migrationFiles embed.FS
```
- **Go concept: `//go:embed`.** A *compiler directive* (a special comment with
  no space after `//`). It copies the matching files into the compiled binary
  and exposes them as a read-only filesystem (`embed.FS`).
- Why: the deployed API binary can run `api migrate` with no SQL files on
  disk next to it. One file to ship, and the SQL can never get out of sync with
  the code.

### Sentinel errors
```go
var (
	ErrNotFound  = errors.New("not found")
	ErrConflict  = errors.New("already exists")
	ErrForbidden = errors.New("not allowed")
)
```
- **Go concept: sentinel errors.** Fixed error values that callers compare
  with `errors.Is(err, store.ErrNotFound)`. Handlers map them to HTTP codes
  (404, 409) without knowing anything about Postgres. That is the boundary:
  Postgres details stay inside `store`.
- `ErrForbidden` is declared for upcoming milestones (ownership checks on
  videos in M2).

### `Store` and `Open`
```go
type Store struct { pool *pgxpool.Pool }

func Open(ctx context.Context, databaseURL string) (*Store, error) {
	pool, err := pgxpool.New(ctx, databaseURL)
	...
	if err := pool.Ping(ctx); err != nil { pool.Close(); return nil, ... }
	return &Store{pool: pool}, nil
}
```
- **Connection pool:** opening a Postgres connection costs a TCP handshake,
  TLS, and authentication (milliseconds). A pool keeps a few connections open
  and lends one to each query. Analogy: a taxi rank instead of calling a new
  taxi company for every trip. pgxpool's default size is max(4, number of CPUs).
- The `pool` field is lower-case (unexported): code outside the package cannot
  run arbitrary SQL, it must use Store's methods.
- `pgxpool.New` does not actually connect yet (lazy). `Ping` forces one real
  connection. *Without Ping:* a wrong password would only show up on the first
  HTTP request, as a 500, instead of at startup.
- `fmt.Errorf("store: connect: %w", err)`: **Go concept: error wrapping.** `%w`
  embeds the original error, adding context ("store: connect: ...") while
  `errors.Is`/`errors.As` can still see the original.
- `(s *Store) Close()`: **Go concept: methods.** `(s *Store)` is the *receiver*:
  this function is called as `st.Close()`. A pointer receiver (`*Store`) means
  the method works on the original, not a copy.

### `Migrate`
```go
sub, _ := fs.Sub(migrationFiles, "migrations")
locker, _ := lock.NewPostgresSessionLocker()
db := stdlib.OpenDBFromPool(s.pool)
defer func() { _ = db.Close() }()
provider, _ := goose.NewProvider(goose.DialectPostgres, db, sub, goose.WithSessionLocker(locker))
provider.Up(ctx)
```
- `fs.Sub` makes `migrations/` the root, so goose sees `00001_init.sql`.
- **Advisory lock:** a lock Postgres holds on a number of your choosing, not on
  a row. The session locker takes one before migrating. If two API instances
  run `migrate` at the same time, the second waits, then sees nothing left to
  do. *Without it:* both could try to create the same tables and one would fail
  halfway.
- goose speaks Go's generic `database/sql` interface; `OpenDBFromPool` wraps
  our pgx pool in that interface. pgx's documentation confirms closing this
  wrapper does **not** close the pool (I checked the source in M1, because
  closing the pool here would break the whole API).
- `defer func() { _ = db.Close() }()`: the linter requires the `Close` error
  to be handled visibly; there is nothing useful to do with it here.
- `Up` applies every migration not yet recorded. Running it again is a no-op
  (tested by `TestMigrateIsIdempotent`).

### `inTx`: the transaction helper
```go
func (s *Store) inTx(ctx context.Context, fn func(pgx.Tx) error) error {
	tx, err := s.pool.Begin(ctx)
	...
	defer func() { _ = tx.Rollback(ctx) }()
	if err := fn(tx); err != nil { return err }
	return tx.Commit(ctx)
}
```
- **Transaction:** a group of statements that all take effect or none do.
  Analogy: a bank transfer debit + credit; never just one of them.
- **Go concept: function parameters of function type.** `fn func(pgx.Tx) error`
  lets callers pass their statements as an anonymous function (a *closure*),
  e.g. `s.inTx(ctx, func(tx pgx.Tx) error { ... })`.
- The deferred `Rollback` is the safety net: if `fn` fails or panics, the
  transaction is rolled back. After a successful `Commit`, Rollback does nothing.
  *Without the defer:* an error path that forgot to roll back would leave the
  connection stuck in an open transaction, holding locks.

### `isUniqueViolation`
```go
var pgErr *pgconn.PgError
if !errors.As(err, &pgErr) || pgErr.Code != "23505" { return false }
return constraint == "" || pgErr.ConstraintName == constraint
```
- Postgres reports errors with 5-character **SQLSTATE codes**; `23505` is
  `unique_violation`.
- **Go concept: `errors.As`.** Walks the wrapped error chain looking for a
  specific *type* (`*pgconn.PgError`) and, if found, stores it in `pgErr`.
  `errors.Is` compares values; `errors.As` extracts types.
- Checking `ConstraintName` (e.g. `users_email_key`) tells us *which* unique
  rule fired, so signup can say "email taken" vs "handle taken".

## Why "insert and catch the error" instead of "check first, then insert"?
Checking `SELECT ... WHERE email = $1` then inserting has a race: two signups
with the same email can both pass the check. The UNIQUE constraint is atomic;
catching its violation is the only correct approach. Interviewers love this.

## M3 changes: `Pool()`
Exposes the connection pool so `pkg/queue` can use the same database and
pool (ADR 0011: the queue lives in Postgres). One pool per process, shared,
rather than two pools competing for the database's connection limit.

## M4 changes: `CheckSchema`
- `Migrate` and the new `CheckSchema` share `withMigrations`, which builds
  the goose provider (embedded files, session locker, pgx adapter) and hands
  it to a function. Same setup, two uses.
- `CheckSchema` calls goose's `HasPending`: are there embedded migrations
  the database has not applied? If yes → `ErrSchemaBehind` ("run `api
  migrate` first").
- The API's `serve` and the worker's `work` call it before anything else.
- **Why** (a real M4 incident): a worker built with migration 00003 ran
  against a database without it; every job encoded for up to 45 s and then
  failed inserting a 360p row. Failing at startup turns a slow, confusing
  failure into an immediate, obvious one. The deploy rule it enforces:
  **migrate first, then roll out new code** (migrations are written to be
  backwards compatible with the old code still running).
- Note: an *older* binary against a *newer* database still starts (pending
  is only about missing migrations); that is what makes rolling deploys
  possible.

## M8 changes
- **Every SQL query is a span.** The pool is built from
  `pgxpool.ParseConfig` so a tracer can be attached:
  `otelpgx.NewTracer(WithSpanNameFunc(SpanName), WithDisableAcquireTracer(),
  WithDisableConnectionDetailsInAttributes())`. In a trace, each query shows
  under the request or job step that ran it.
- **No query parameters are recorded** (they include emails and password
  hashes); the statement text is an attribute, the values are not.
- **No "waiting for a connection" spans**: they doubled the span count for
  little information (we saw them in the first traces and turned them off).
- **`SpanName(sql)`**: names a span "UPDATE jobs", "INSERT jobs",
  "SELECT videos", "BEGIN". A regex finds the first UPDATE/INSERT
  INTO/DELETE FROM/SELECT...FROM and its table, because many of our
  statements start with a CTE (`WITH claimed AS (UPDATE jobs ...)`) where the
  first word says nothing. Otherwise the first word, else "query".
  - Why not the whole statement as the name: span names should be few and
    stable, like metric labels; trace tools group by name.
- Concept: **instrumentation library** = a package that adds spans to a
  library you use (here pgx) through its hook (`ConnConfig.Tracer`).
