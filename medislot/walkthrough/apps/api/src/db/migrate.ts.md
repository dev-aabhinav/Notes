# `apps/api/src/db/migrate.ts`

## Purpose
A ~40-line migration runner: applies new `.sql` files from `db/migrations` in
order and records them in `schema_migrations`.

## Block by block
- `pool.connect()` takes **one** connection and keeps it for the whole run.
  Advisory locks and transactions belong to a connection, so every step must
  use the same one.
- `SELECT pg_advisory_lock(727001)`: an **advisory lock** is a named lock
  Postgres holds for you; the meaning is up to the app. If two deploys start at
  once, the second waits here until the first finishes, so no migration runs twice.
- `CREATE TABLE IF NOT EXISTS schema_migrations`: the runner's own record
  of which files are done.
- `.filter(.sql).sort()`: zero-padded names (`0001_…`) make alphabetical =
  intended order. `0010` would sort after `0009` correctly; `10` would not.
- For each new file: `BEGIN` → run the SQL → insert its name → `COMMIT`.
  Recording the name in the **same transaction** is the key: a file is either
  fully applied *and* recorded, or neither. Postgres can roll back schema
  changes (DDL) inside a transaction, which many databases can't.
- On error: `ROLLBACK` and throw `Migration X failed: …` with the original as `cause`.
- `finally`: unlock and `client.release()`. Forgetting `release()` leaks a
  pool connection forever.
- `MIGRATIONS_DIR` uses `import.meta.dirname` (the folder of this file) so the
  script works from any working directory, including inside Docker.

## Edge cases
Re-running applies nothing ("Database is up to date"). A broken file leaves the DB
exactly as before that file. Concurrent runners serialise on the lock.

## Tests
`global-setup.ts` migrates the test database before every test run; CI runs
`npm run db:migrate` against an empty database.
