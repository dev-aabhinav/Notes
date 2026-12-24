# `app/migrations/001_incidents.sql`

The patient files.

```mermaid
erDiagram
    incidents ||--o{ alerts : "set off by"
    incidents ||--o{ evidence : "has"
    incidents ||--o{ timeline : "has"
    incidents {
        bigint id
        text system
        text severity
        text status
        timestamptz last_alert_at
        timestamptz investigated_at
    }
    alerts {
        text fingerprint
        timestamptz starts_at
        timestamptz ends_at
    }
    evidence {
        text ref
        text query
        text summary
        jsonb data
    }
    timeline {
        timestamptz at
        text kind
        text message
    }
```

- **`GENERATED ALWAYS AS IDENTITY`**: PostgreSQL gives out the numbers.
- **`REFERENCES incidents`**: a **foreign key**. An alert cannot belong to an incident that does not exist.
- **`CHECK (status IN (...))`**: the database refuses any other status, even if our code has a bug.
- **`UNIQUE (fingerprint, starts_at)`**: the second safety net against duplicates. The fingerprint alone is not enough: next week, the same alert has the same fingerprint.
- **`investigated_at` empty** means "work to do". The table itself is the list of open work, so we need no job queue.
- **`timestamptz`**: a time with a time zone. *Without it,* 10:00 could mean Berlin or Delhi.
- **`clock_timestamp()`** instead of `now()`: inside one transaction, `now()` always gives the same time, and the timeline would show several steps at the same moment.
- **`jsonb`**: JSON that PostgreSQL can search. Good for data whose shape differs from source to source.
- **`CREATE INDEX ON alerts (incident_id)`**: finds the alerts of one incident without reading the whole table. PostgreSQL does **not** create this by itself for a foreign key.
