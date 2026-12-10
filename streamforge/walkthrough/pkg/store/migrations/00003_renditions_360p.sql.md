# `pkg/store/migrations/00003_renditions_360p.sql`

## What this file is for (plain English first)
The database had a rule listing the allowed rendition names: 240p, 480p,
720p, 1080p. M4 added 360p to the ladder, so the rule must change. Migrations
are the only way the schema changes: a numbered file, applied once, in order.

## Concepts introduced here
- **CHECK constraint**: a condition every row must satisfy, enforced by the
  database itself.
- **Constraint names**: when 00001 wrote `CHECK (name IN (...))` inline,
  Postgres named it `<table>_<column>_check` = `renditions_name_check`.
  That name is how we drop it.
- **Postgres cannot edit a constraint in place**: drop it, add a new one.
  (Adding a CHECK scans the table to validate existing rows; instant here,
  since the table is tiny.)
- **Down migration**: undoes the Up, for rolling back.

## The file
```sql
-- +goose Up
ALTER TABLE renditions DROP CONSTRAINT renditions_name_check;
ALTER TABLE renditions ADD CONSTRAINT renditions_name_check
    CHECK (name IN ('240p', '360p', '480p', '720p', '1080p'));

-- +goose Down
DELETE FROM renditions WHERE name = '360p';
ALTER TABLE renditions DROP CONSTRAINT renditions_name_check;
ALTER TABLE renditions ADD CONSTRAINT renditions_name_check
    CHECK (name IN ('240p', '480p', '720p', '1080p'));
```
- goose runs each migration in a transaction, so the drop and the add happen
  together: there is no moment without a constraint.
- The Down first deletes 360p rows, because the old constraint would reject
  them and the rollback would fail. Rolling back loses those rows (and the
  videos keep their other rungs): acceptable for a rollback.

## The lesson from M4 (real)
The benchmark worker was built with this migration but the local database
had not run it. Every job encoded for 15-45 s and then failed on insert
("violates check constraint renditions_name_check"). Retries recovered after
`api migrate`, but it led to `store.CheckSchema`: the API and worker now
refuse to start when the database is behind the code. Deploy order: migrate
first, then new binaries.

## What would break if removed
Every video at 360p or above would fail at the publish step.
