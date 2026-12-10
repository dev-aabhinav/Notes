# `pkg/store/migrations/00002_uploads.sql`

## What this file is for
The second migration: adds the `uploads` table and a `source_key` column on
`videos`. Migrations run in order (`00001`, then `00002`) and goose records
which have run, so a database at M1 gets exactly this change.

Film-studio picture: the delivery log at the vault desk. One line per film
delivery: who is delivering, which vault shelf (`object_key`), the vault's
own delivery number (`s3_upload_id`), how many reels to expect, and when we
last heard from the courier.

## Line by line
- `video_id uuid PRIMARY KEY REFERENCES videos (id) ON DELETE CASCADE`:
  **one upload per video**, enforced by making the video id the primary key.
  Delete the video and its upload row goes too.
- `user_id ... REFERENCES users`: stored directly (not just via the video's
  channel) so "this user's active uploads" is one indexed lookup.
- `object_key`: always `originals/<video id>/source`, derived from the id.
  Never user input, so a filename like `../../etc` can never become a key.
- `s3_upload_id`: storage's id for the multipart upload. Never sent to the
  browser (the Go struct tags it `json:"-"`).
- `filename ... CHECK (char_length(filename) BETWEEN 1 AND 255)`: the database
  repeats the API's validation, so a bug in the API cannot store bad data.
  `char_length` counts characters, not bytes (an emoji is one character).
- `size_bytes CHECK (> 0)`: declared by the client; verified on complete.
- `part_size CHECK (>= 5242880)` (5 MiB) and `part_count BETWEEN 1 AND 10000`:
  S3's own rules, written into the schema so a wrong plan fails loudly here
  instead of mysteriously at storage.
- `status ... CHECK (status IN ('active','completed','aborted','expired'))`:
  text + CHECK, not an enum type (same choice as M1: adding a state is a
  simple constraint change).
- `last_activity_at`: bumped whenever parts are signed. The sweeper expires
  uploads where this is older than 24 h.
- `finished_at`: NULL while active.

### Partial indexes
```sql
CREATE INDEX uploads_user_active_idx ON uploads (user_id) WHERE status = 'active';
CREATE INDEX uploads_stale_idx ON uploads (last_activity_at) WHERE status = 'active';
```
**Concept: partial index.** An index that only contains rows matching the
`WHERE`. Finished uploads pile up forever, but both hot queries ("how many
active uploads does this user have?" and "which active uploads went quiet?")
only care about active ones. The index stays tiny and the planner uses it
because the query's `WHERE` matches the index's.

### `ALTER TABLE videos ADD COLUMN source_key text`
Where the worker (M3/M4) will find the original. NULL until the upload
completes. Adding a nullable column with no default is instant in Postgres
(no table rewrite).

### The Down section
Reverses Up in **reverse order**: drop the column, drop the table. I ran
Down then Up to check it works. Remember from M1: goose reads lines starting
with `-- +goose`, which is why no comment in this file contains that marker
except the two real annotations.

## What would break if removed
- Without the primary key on `video_id`, a bug could start two storage
  uploads for one video and the API would not know which to complete.
- Without the partial indexes, the quota check and the sweeper would scan
  every upload ever made: fine at 100 rows, slow at a million.
