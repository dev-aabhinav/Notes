# `apps/api/src/db/types.ts`

## Purpose
A TypeScript description of every table, used by Kysely to type-check queries.
`db.selectFrom('users').select('emial')` is a compile error.

## Concepts
- `interface`: describes an object's shape (types only, erased at runtime).
- `Generated<T>`: the database supplies a default, so the column is optional on insert.
- `ColumnType<Select, Insert, Update>`: different types for reading vs writing.
  E.g. `created_at` is a `Date` when read, optional on insert, and `never`
  on update (you can't change it).
- `Selectable<T>` / `Insertable<T>`: Kysely helpers deriving the read/insert shapes.

## Notes
- `pg` returns `timestamptz` as JS `Date`, `time` as a string `'09:00:00'`,
  `date` as a string, `count(*)` as a **string** (bigint can exceed JS's safe
  integer range). That's why counts are wrapped in `Number(...)`.
- These types are written by hand to match the SQL. The risk is drift: if a
  migration changes a column and this file isn't updated, TypeScript trusts
  the wrong type. Integration tests catch most mismatches. (A generator like
  `kysely-codegen` could produce this file; skipped to keep fewer tools.)
