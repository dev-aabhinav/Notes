# `app/migrations/003_diagnosis.sql`

- **`incident_id` is the primary key**: one diagnosis for each incident. A repeated investigation replaces the old one.
- **`model` and `prompt_version`**: who wrote it, and with which instructions.
- **`hypotheses jsonb`**: causes and claims are always read together, so they stay together in one field. Migration 004 adds the claims that were removed.
- **`action`** has no check in the database. The code has the list, and two lists would drift apart.
