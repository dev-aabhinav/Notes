# `docker-compose.yml`

## Purpose
Starts **Postgres 16** and **Redis 7** locally with one command
(`docker compose up -d --wait`). The apps run outside Docker for instant reload.

## Concepts
- **Docker container**: a packaged, isolated process with its own filesystem.
  Here: the official Postgres and Redis images; nothing to install by hand.
- **Volume** (`pgdata`, `redisdata`): storage that survives container restarts.
  `docker compose down -v` deletes it.
- **Healthcheck**: a command Docker runs to decide the service is *ready*, not
  just started. `--wait` blocks until both are healthy, so tests don't start
  against a database still booting.

## Notable lines
- `postgres:16-alpine`: pinned major version; `alpine` = small image.
- `POSTGRES_PASSWORD: medislot`: local-only throwaway. Real credentials live
  in the hosting dashboard, never in the repo.
- `TZ`/`PGTZ: UTC`: server defaults to UTC (the pool also forces it per
  connection, belt and braces).
- `pg_isready`: Postgres's own "can I connect?" tool.
- Redis `--appendonly yes`: writes every change to disk. Without it, a Redis
  restart would lose queued jobs like "release this hold in 5 minutes"
  (though correctness never depends on Redis, see ADR 0003).

## M4: Mailpit
`axllent/mailpit` (pinned minor version): a fake mail server. Port 8025 = web
inbox + HTTP send API (what MediSlot uses), 1025 = SMTP (unused). Every email
the worker sends lands there; nothing reaches a real inbox.
