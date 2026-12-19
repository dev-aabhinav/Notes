# `docker-compose.yml`

## What this file is for
Describes every service of the local stack so one command starts them all:
`docker compose up -d`. In M1: Keycloak's database, Keycloak, and the simulator.
Airflow, the warehouse and Grafana join later.

**Analogy.** The hostel's floor plan and opening checklist: which rooms exist
(services), which doors connect them (network), which cupboards keep their
contents overnight (volumes), and the order to open them ("don't open the gate
until the guard's logbook room is ready": `depends_on` + healthchecks).

## Docker concepts (first time they appear)
- **Image**: a read-only template (OS files + program), e.g. `postgres:18`.
- **Container**: a running instance of an image. Delete it and its files are
  gone, unless they live in a volume.
- **Volume**: storage managed by Docker that survives container restarts and
  re-creation. `docker compose down -v` deletes volumes too.
- **Compose network**: Compose puts all services on one private network where
  each service is reachable by its **service name** (`keycloak-db`,
  `keycloak`). That's why the simulator uses `http://keycloak:8080`.
- **Port mapping** `"8080:8080"`: host port 8080 → container port 8080, so your
  browser can open `http://localhost:8080`.
- **Healthcheck**: a command Docker runs periodically; the container is
  "healthy" when it succeeds.
- **`depends_on: condition: service_healthy`**: don't start this service until
  that one is healthy. Without it, Keycloak would start before Postgres accepts
  connections and crash-loop.

## Block by block

### Header and `name:`
The comment explains `${VAR:?msg}`: **Compose variable interpolation** reads
`.env`; the `:?` form makes Compose **refuse to start** with that message if the
variable is empty. Same "fail fast on missing secrets" rule as `config.py`, but
at the infrastructure level. `${VAR:-default}` (used for non-secrets) means "use
the default if empty". `name:` fixes the project name, so container names are
predictable (`auth-events-pipeline-keycloak-1`).

### `keycloak-db`
- `image: postgres:18`: same major version Keycloak 26.8 tests against (ADR 0002).
- `POSTGRES_DB/USER/PASSWORD`: the official image creates this database and
  user on first start.
- Volume mounted at `/var/lib/postgresql`, **not** `/var/lib/postgresql/data`:
  from PostgreSQL 18 the official image stores data in a version-specific
  sub-folder (`/var/lib/postgresql/18/docker`), and the image's docs recommend
  mounting the parent. *Mount the old path:* data could end up outside the
  volume and vanish when the container is re-created.
- Healthcheck: `pg_isready` is Postgres's own "can I connect?" tool.
- `restart: unless-stopped`: Docker restarts it after a crash or reboot, unless
  you stopped it yourself.

### `keycloak`
- `command: ["start-dev", "--import-realm"]`:
  - `start-dev` = development mode: plain HTTP allowed, no cluster cache. Fine
    locally; never in production (there: `start` with TLS and a hostname).
  - `--import-realm` imports every JSON file in `/opt/keycloak/data/import` at
    start. Strategy is **IGNORE_EXISTING** (seen in the log): if the realm
    already exists it is left alone, so restarts keep your events. To re-import
    after editing the JSON, you must delete the volume (`down -v`).
- `KC_DB*`: connect to the `keycloak-db` service instead of the built-in dev
  file database.
- `KC_BOOTSTRAP_ADMIN_*`: creates the first admin in the `master` realm (for
  the admin console). Only applied when the master realm has no admin yet.
- `KC_HEALTH_ENABLED`: turns on `/health/ready` on the **management port 9000**
  (separate from the public 8080, so health endpoints are never exposed to
  users).
- `KC_HOSTNAME: http://localhost:8080`: **added after a real bug.** Keycloak
  writes its URL into tokens: the issuer, and since the CVE-2026-19688 fix
  also the Admin API audience. A token fetched via `localhost` and one fetched
  via `keycloak:8080` would otherwise differ. A fixed hostname makes them
  consistent.
- `KC_PROXY_HEADERS: xforwarded`: trust `X-Forwarded-For`, so Keycloak records the
  fake IP the simulator sends instead of the container's IP. The comment says
  why this is safe *here* (Keycloak is reachable only inside Compose and on
  localhost) and dangerous elsewhere: if anyone on the internet can set this
  header, they can spoof their IP in your security logs.
- `PIPELINE_CLIENT_SECRET`, `SIM_STAFF_PASSWORD`: not used by Keycloak itself;
  they're passed so the realm import file can reference them as `${...}`
  placeholders. The committed JSON contains no secrets.
- `volumes: ./deploy/keycloak:/opt/keycloak/data/import:ro`: a **bind mount**
  (a folder of your repo appears inside the container), read-only (`:ro`).
- Healthcheck: the Keycloak image has no `curl`, so the check uses a bash
  feature: `exec 3<>/dev/tcp/127.0.0.1/9000` opens a TCP connection as file
  descriptor 3, `printf` writes a raw HTTP request to it, and `grep -q '"UP"'`
  reads the response. `start_period: 30s` gives Keycloak time to boot before
  failures count.

### `simulator`
- `build:` builds the image from `deploy/simulator/Dockerfile` with the repo as
  **build context** (the files Docker may copy; filtered by `.dockerignore`).
- Environment: the internal Keycloak URL, the two passwords (required), and
  tunables with defaults.
- `command: ["forever"]`: seed the residents, then normal traffic forever.
- `depends_on: keycloak: service_healthy`.

### `volumes:`
Declares the named volume `keycloak-db-data`.

## How to run
```bash
cp .env.example .env   # fill in the CHANGE_ME values
docker compose up -d --build
docker compose ps                    # all healthy / up
docker compose logs -f simulator     # JSON summary lines
docker compose run --rm simulator run --mode spike --minutes 1
docker compose down        # stop (keeps data);  down -v  also deletes data
```

## What would break if we removed...
- **`depends_on ... service_healthy`**: Keycloak starts before Postgres is ready
  and fails; the simulator seeds before Keycloak is ready.
- **`KC_HOSTNAME`**: tokens from inside and outside Docker carry different
  issuers/audiences, and Admin API calls can fail with 401 depending on how the
  token was fetched.
- **`KC_PROXY_HEADERS`**: every event's IP would be the simulator container's
  address: IP-based analysis (brute force from one IP) becomes impossible.
- **`:?` on secrets**: Compose would start Postgres with an empty password,
  which the image refuses (and you'd debug a confusing error).
