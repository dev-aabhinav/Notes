# `docker-compose.yml`: local MongoDB and Redis

## What this file is for

Starts the two databases the app needs on your machine with one command, with the same engines and
versions as CI.

**Hostel analogy.** Instead of building a records room and a notice board in your own room, you
rent prefabricated ones (containers) that appear when you say `up` and vanish when you say `down`.

## Concepts first used here

- **Container:** a packaged, isolated process with its own filesystem (from an *image* such as
  `mongo:8.0`). Same image = same software everywhere.
- **Port mapping `'27017:27017'`:** `host:container`. Your app on the laptop reaches the container
  at `localhost:27017`.
- **Volume `mongo-data:/data/db`:** MongoDB's files live in a named Docker volume, so data survives
  `docker compose down` (use `down -v` to wipe it). Redis has no volume: in Huddle it only holds
  disposable data (pub/sub, presence).
- **Healthcheck:** Docker runs the command periodically; the container is "healthy" once it
  succeeds. `docker compose up -d --wait` blocks until both are healthy, so tests never start
  before MongoDB accepts queries.
  - MongoDB: `mongosh --eval 'db.adminCommand("ping").ok'`.
  - Redis: `redis-cli ping` (answers `PONG`).

## Why pin `mongo:8.0` and `redis:7.4-alpine`

`latest` could change under us between runs. Pinned major/minor versions make local, CI and
(as close as possible) production match. `alpine` is a small Linux base, so the download is faster.

## Commands

```bash
docker compose up -d --wait mongo redis
```

```bash
docker compose down
```
