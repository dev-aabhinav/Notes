# `apps/api/src/db/database.ts`

Creates the Kysely instance on top of the existing `pg.Pool`.

- **Kysely** = a type-safe SQL *query builder*, not an ORM. You write
  `db.selectFrom('users').selectAll().where('email', '=', email)` and it
  produces `select * from "users" where "email" = $1` with `email` sent
  separately as a **parameter**. Parameters are never parsed as SQL, so input
  like `' OR 1=1 --` is just a strange email: **no SQL injection**.
- Sharing the pool with the health checks means one set of connections per process.
- `type DB = Kysely<Database>`: the type every route receives.
- `db.destroy()` (in `server.ts`) closes the underlying pool.
