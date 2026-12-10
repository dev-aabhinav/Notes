# `db/migrations/0001_users.sql`

## Purpose
Enables the `btree_gist` extension and creates `users`: everyone who can log
in, with exactly one role.

**Clinic analogy:** the list of people allowed past the front desk, and the
colour of their badge (patient, doctor, clinic admin).

## SQL concepts introduced
- **Migration**: a numbered SQL file that changes the schema. Applied once,
  in order, never edited afterwards (add a new file instead).
- **Extension**: optional Postgres feature you switch on. `btree_gist` lets one
  `EXCLUDE` constraint combine `=` on normal columns with `&&` (overlaps) on
  ranges. Needed in 0003 and 0004.
- **Primary key / UNIQUE / CHECK / NOT NULL / DEFAULT**: rules the database
  enforces on every insert and update, whatever the application does.

## Line by line
- `id uuid PRIMARY KEY DEFAULT gen_random_uuid()`: random 128-bit ids.
  Sequential ids (1, 2, 3) in URLs reveal user counts and invite guessing
  `/users/124`. Trade-off: 16 bytes vs 8, slightly bigger indexes (ADR 0013).
- `email text NOT NULL UNIQUE CHECK (email = lower(email))`: the app
  lower-cases emails (Zod), and the DB *refuses* anything else, so
  `A@x.com` and `a@x.com` can never be two accounts. UNIQUE also creates an
  index, making login's `WHERE email = $1` fast.
- `password_hash`: never the password (see `password.ts`).
- `role text CHECK (role IN (...))`: text + CHECK instead of `CREATE TYPE … AS ENUM`
  because enum values can't be removed or reordered later.
- `timezone DEFAULT 'Asia/Kolkata'`: for *display* only. Stored times are UTC.

## Tests
`apps/api/test/schema.test.ts`: upper-case email rejected (23514), unknown role
rejected. `auth.test.ts`: duplicate email (any case) → 409.

## What breaks if you remove…
| Line | Effect |
|---|---|
| `CHECK (email = lower(email))` | A bug or script inserting mixed case creates duplicate accounts |
| `UNIQUE` on email | Two simultaneous signups could create two accounts with one email |
