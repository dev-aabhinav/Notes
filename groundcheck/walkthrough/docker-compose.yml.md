# `docker-compose.yml`: the local stack

## What it is for
**Analogy.** Setting up the whole newsroom for a rehearsal: the desk (API), the archive room (Postgres) and the quick-notes board (Redis), connected and started with one command.

**Technical.** Docker Compose starts several containers on a private network from one YAML file: `docker compose up --build`. In M0 the API does not use Postgres/Redis yet; they are here so the local stack matches the target architecture from day one.

## Block by block

### `api`
- `build.context: .` + `dockerfile: deploy/api.Dockerfile`: build from the repo root using our Dockerfile.
- `ports: "8000:8000"`: host port 8000 → container port 8000.
- `env_file` with `required: false`: load `.env` if present; a fresh clone without `.env` still starts, using safe defaults (demo mode on).
- `environment`: overrides the database and Redis URLs to use **service names** (`postgres`, `redis`) as hostnames. Inside the Compose network each service is reachable by its name; `localhost` inside the API container would mean the API container itself.
- `depends_on ... condition: service_healthy`: start the API only once Postgres and Redis pass their health checks, not merely once their containers exist.

### `postgres`
- `image: postgres:16-alpine`: official image, Alpine variant (small).
- `POSTGRES_USER/PASSWORD/DB`: the image creates this user and database on first start. Development-only values.
- `volumes: pgdata:/var/lib/postgresql/data`: a named volume so data survives `docker compose down` (it is deleted only with `down -v`).
- `healthcheck: pg_isready`: Postgres's own readiness tool.

### `redis`
- `image: redis:7-alpine`, `healthcheck: redis-cli ping` (expects `PONG`).

### `volumes: pgdata:`
Declares the named volume.

## Verified in M0
All three services reached `healthy` and `/health` answered through port 8000.

## What would break if removed…
- `condition: service_healthy`: from M6 on, the API could start before Postgres accepts connections and crash at startup.
- The `environment` overrides: the API would try `localhost:5432` inside its own container and fail to connect.
