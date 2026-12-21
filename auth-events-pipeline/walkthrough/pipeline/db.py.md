# `pipeline/db.py`

## What this file is for
Opens a connection to the warehouse and applies pending migrations from `sql/`.

**Analogy.** The office manager who checks a list on the wall ("furniture
installed: 001") before assembling anything new, and locks the door while
assembling so two people never build the same cabinet twice.

## Concepts
- **psycopg 3**: the standard PostgreSQL driver for Python. `psycopg.connect()`
  returns a connection; by default a **transaction** begins automatically at the
  first statement and nothing is saved until `commit()`. Used as a context
  manager (`with connect(...) as conn:`), it commits on success and rolls back
  on an exception, then closes.
- **`conn.transaction()`**: an explicit transaction block. Nested blocks become
  **savepoints**: inner work can be undone without ending the outer transaction.
- **Advisory lock**: a lock on an arbitrary number that means whatever your
  application decides. `pg_advisory_xact_lock(n)` waits until no one else holds
  lock `n`, and releases it automatically at the end of the transaction.
- **Schema migration**: versioned, ordered changes to the database structure,
  recorded so each runs once (tools like Alembic or Flyway do this; ours is
  ~20 lines so I can explain every line).

## Block by block
- `SQL_DIR`: `sql/` relative to this file (`parents[1]` = repo root), so it
  works from any current directory.
- `MIGRATION_LOCK_ID`: any constant; it just has to be the same everywhere.
- **`connect(settings)`**: `psycopg.connect(**settings.warehouse_connect_kwargs(),
  connect_timeout=10)`. Separate keyword arguments, so passwords with special
  characters need no escaping. The timeout stops a run from hanging forever if
  the database is unreachable. (The `type: ignore` is because psycopg's type
  hints don't accept a `dict[str, str | int]` unpacked into its keywords.)
- **`migrate(conn)`**:
  1. One outer transaction.
  2. Take the advisory lock. In M5 several Airflow tasks may start at once; the
     second waits, then sees 001 already applied. *Without it:* both could try
     `CREATE TABLE pipeline_state` and one would crash with "already exists".
  3. `CREATE TABLE IF NOT EXISTS schema_migrations`: the list on the wall.
  4. For each file matching `NNN_*.sql`, sorted by name, not yet recorded: run
     it inside a savepoint and record its name.
  5. Return the names applied, so the CLI can print `{"applied": [...]}`.
- Running a whole file with `conn.execute(path.read_text())`: with no
  parameters psycopg sends the text as is, and PostgreSQL accepts several
  statements in one simple query.

## Edge cases and tests
| Case | Test |
|---|---|
| Fresh database → 001 applied; second call applies nothing | `test_migrations_apply_once_and_are_idempotent` (integration) |
| Real CLI: `migrate` twice | `bench/results/2026-12-20-m2-extract-cli/output.jsonl`: `["001_..."]` then `[]` |

## What would break if we removed...
- **The advisory lock**: concurrent migrators race; one fails.
- **Recording versions**: every run would re-execute 001 and fail on
  "relation already exists" (the file uses plain `CREATE TABLE` on purpose:
  a migration that silently does nothing would hide mistakes).
- **The savepoint per file**: fine today with one file; with many, a failure
  would still roll back everything because of the outer transaction, so the
  savepoint mainly makes the intent explicit.

## M4 change: autocommit (ADR 0023)
**What I found.** I tested the assumption "a `with conn.transaction():` block
commits when it ends" with a probe: run a SELECT, then create a table inside a
transaction block, then raise. After reconnecting, the table was **gone**.

**Why.** A psycopg connection is non-autocommit by default: the first
statement opens a transaction implicitly ("implicit transaction"). A later
`conn.transaction()` sees a transaction already in progress and creates a
**savepoint** inside it instead of a real transaction. The savepoint is
"released" at the end of the block, but nothing reaches the database for good
until the *outer* transaction commits, which happened only when the
`with connect(...)` block exited successfully.

**Fix.** `connect()` now passes `autocommit=True`. Each statement outside a
block commits by itself, and every `with conn.transaction():` is a real
`BEGIN … COMMIT` (nested blocks still become savepoints, which is what
`migrate` wants per file). The options go through a `dict[str, Any]`, which
also removed the old `type: ignore`.

**Lesson worth telling in an interview:** a crash-safety property you haven't
tested is a guess. One five-line probe disproved a claim that had been in the
docs for a milestone.
