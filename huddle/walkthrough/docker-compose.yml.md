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

## Updated in M6: a local TURN server (coturn)

### The `turn` service
- `image: coturn/coturn:4.7`, under `profiles: ['turn']`: a **profile** means it only starts when
  asked (`docker compose --profile turn up -d turn`), so a normal `docker compose up` doesn't run it.
- `network_mode: host`: the container uses the machine's network directly. TURN allocates a UDP
  port per relayed call (here 49160–49200); publishing a range through Docker's port mapping is
  slow and NAT inside Docker confuses the addresses TURN advertises. Host networking works on
  Linux; Docker Desktop (Mac/Windows) would need the ports published instead (noted in the file).
- Flags: `--use-auth-secret` + `--static-auth-secret=$${TURN_SECRET}` (the HMAC credentials
  scheme; `$$` stops Compose from substituting it, so the variable reaches the container and coturn's
  start script expands it there), `--realm`,
  `--fingerprint`, `--no-cli`, no TLS/DTLS (local only), `--allow-loopback-peers` (lets a relay
  reach 127.0.0.1, needed when both browsers are on this machine; **dev only**), logs to stdout.
- Checked by experiment: with the right secret Chromium got a `relay` candidate, with a wrong one none.

## Updated in M7
MongoDB and Redis ports are published on `127.0.0.1` only. Neither has a password in development,
so publishing on every interface would expose them to anyone on the same network.
