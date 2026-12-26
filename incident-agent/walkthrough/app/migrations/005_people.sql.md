# `app/migrations/005_people.sql`

Four new columns for what people decide: `decision`, `resolved_at`, `real_cause`, `what_helped`. All can be empty.

**`CHECK (decision IN (...))`**: the database itself refuses anything else, even if the code has a mistake.
