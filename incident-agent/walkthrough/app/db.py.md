# `app/db.py`

## `make_pool`
Opening a database connection takes several steps, so a **pool** keeps a few open and lends them out.
- **`open=False`**: do not connect yet. `async with` in `main.py` does it.
- **`dict_row`**: a row is `{"id": 1}` and not `(1,)`. *Without it,* a new column could shift the positions.
- **`type Pool = ...`**: a short name for a long type.

## `migrate`
Runs each SQL file once, in the order of its number, and remembers the name.
- **`pg_advisory_xact_lock(1)`**: a lock with a number we chose. If two services start together, the second waits. It ends with the transaction.
- **All in one transaction**: PostgreSQL can undo even `CREATE TABLE`. If a file has a mistake, nothing is half done.
- **Never change a file that has already run.** It would not run again. Write `002_...sql`.
