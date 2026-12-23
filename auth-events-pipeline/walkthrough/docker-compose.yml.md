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


## M5: Airflow services (added 2026-12-23)

**Analogy.** A new wing of the hostel: the alarm clock room (scheduler), the
notice board where everyone sees the schedule (api-server and UI), the
secretary who reads the instruction cards (DAG processor), and Airflow's own
filing cabinet (metadata DB). Two caretakers come in once at opening time and
leave: one sets up Airflow's cabinet (`airflow-init`), one sets up the
warehouse tables (`pipeline-migrate`).

```mermaid
flowchart TD
    ADB[(airflow-db)] --> INIT["airflow-init (one-shot)<br/>db migrate + admin user"]
    WDB[(warehouse-db)] --> MIG["pipeline-migrate (one-shot)<br/>python -m pipeline migrate"]
    INIT --> API["airflow-apiserver :8081<br/>UI + REST + Task Execution API"]
    INIT --> DP[airflow-dag-processor]
    API --> SCH["airflow-scheduler<br/>LocalExecutor runs the tasks"]
    MIG --> SCH
    KC[keycloak healthy] --> SCH
```

### New concepts
- **YAML anchor and merge (`x-airflow-common: &airflow-common`, `<<:
  *airflow-common`).** Define a block once and reuse it in each Airflow
  service. Keys starting with `x-` are ignored by Compose itself, so they are
  a safe place for shared blocks. `environment: &airflow-env` is a second
  anchor, so `airflow-init` can add its own variables on top
  (`<<: *airflow-env`).
- **`depends_on: condition: service_completed_successfully`.** Wait until a
  one-shot container has *exited with code 0*. If init fails, nothing that
  depends on it starts.
- **`AIRFLOW__SECTION__KEY` environment variables.** These set any Airflow
  config option (`[core] executor` → `AIRFLOW__CORE__EXECUTOR`).
- **`AIRFLOW_CONN_<ID>` / `AIRFLOW_VAR_<KEY>`.** These define a Connection or
  Variable from an env var. The value can be JSON. Compose fills the
  `${...}` placeholders from `.env`.

### Block by block
- **Shared settings.**
  - `LocalExecutor`.
  - The FAB auth manager (a real login from `.env`).
  - `SQL_ALCHEMY_CONN` to `airflow-db`. The password is inside a URL, hence
    "URL-safe characters only" in `.env.example`.
  - `FERNET_KEY`: encrypts anything stored in the metadata DB.
  - `LOAD_EXAMPLES=false`.
  - `DAGS_ARE_PAUSED_AT_CREATION=false`, so `docker compose up` starts the
    schedule.
  - `EXECUTION_API_SERVER_URL` and `JWT_SECRET`. In Airflow 3, tasks report
    to the api-server with short-lived signed tokens, not straight to the
    database.
  - `API__SECRET_KEY` (UI sessions) and `API__BASE_URL` (used for the log
    links in alerts).
- **The pipeline's Connections and Variables.**
  - `AIRFLOW_CONN_KEYCLOAK_PIPELINE`: http, host `keycloak`, port 8080, login
    = client id, password = client secret, extra realm.
  - `AIRFLOW_CONN_WAREHOUSE`: postgres, schema = database name.
  - `AIRFLOW_VAR_IP_HASH_KEY`.
  - `AIRFLOW_VAR_ALERT_WEBHOOK_URL`, which defaults to empty.
  - The `>-` YAML block folds the multi-line JSON into one line.
- **Tunables.** `EXTRACT_OVERLAP_MINUTES` and the like, passed as plain env
  vars, which `pipeline.config` reads as on the host.
- **Volumes.** `./dags` read-only (edit a DAG and it is re-parsed), and the
  named volume `airflow-logs`. The scheduler writes task logs to it, and the
  api-server reads them for the UI.
- **`pipeline-migrate`.** Same image; entrypoint `python -m pipeline migrate`;
  `restart: "no"`. It has to pass `PIPELINE_CLIENT_SECRET` and `IP_HASH_KEY`
  too, because `load_settings` checks all required secrets, even for migrate.
- **`airflow-db`.** PostgreSQL 18 (supported by Airflow 3.4.1, which I
  checked in its docs). It is separate from the warehouse, so orchestration
  state and pipeline data never mix (ADR 0007).
- **`airflow-init`.** It runs as root (`user: "0:0"`) only to
  `chown -R 50000:0 /opt/airflow/logs` (a new named volume is owned by root),
  then `exec /entrypoint airflow version`. The image's entrypoint script reads
  `_AIRFLOW_DB_MIGRATE=true` and `_AIRFLOW_WWW_USER_CREATE=true` and does the
  migration and admin-user creation before running the command.
- **`airflow-apiserver`.** It maps `8081:8080`, because Keycloak already has
  8080 on the host. Its healthcheck is `curl /api/v2/monitor/health`.
- **`airflow-scheduler`.**
  - It waits for init, migrate, a healthy api-server, and a healthy Keycloak.
  - With LocalExecutor it runs the tasks, so it must reach Keycloak and the
    warehouse over the Compose network.
  - Its healthcheck is `airflow jobs check --job-type SchedulerJob`.
- **`airflow-dag-processor`.** It parses `dags/` and stores the serialized
  DAGs. In Airflow 3 this is its own process.
- **No triggerer.** Only deferrable tasks (tasks that wait asynchronously)
  need one, and there are none.
- **New volumes:** `airflow-db-data`, `airflow-logs`.

### What would break if removed
- **`DAGS_ARE_PAUSED_AT_CREATION=false`:** the DAGs would sit paused until
  someone clicks in the UI, so `docker compose up` would not start the
  schedule.
- **The chown in init:** the scheduler (uid 50000) could not write task logs
  to the root-owned volume, and tasks would fail.
- **`service_completed_successfully` on `pipeline-migrate`:** the first task
  could run before `fact_auth_events` exists.
- **`EXECUTION_API_SERVER_URL`:** tasks could not report their state, and
  every task would fail at start.

### Verified (2026-12-23)
`docker compose up -d --build`:
- All long-running services became healthy.
- `airflow-init` and `pipeline-migrate` exited 0. Init logged
  `User "admin" created with role "Admin"` and `3.4.1`.
- `airflow dags list` showed both DAGs unpaused, with no import errors.

## M6: BigQuery settings and the key file (added 2026-12-23)
- **Five `BIGQUERY_*` variables** were added to the Airflow environment
  anchor, with defaults, so `.env` only needs `BIGQUERY_PROJECT`.
- **`GOOGLE_APPLICATION_CREDENTIALS: ${BIGQUERY_PROJECT:+/opt/airflow/secrets/gcp-key.json}`.**
  This is Compose's `${VAR:+value}` form: `value` if `VAR` is set and
  non-empty, otherwise empty.
  - With no project, the containers get an empty key path, so BigQuery is
    off.
  - With a project, they get the in-container path of the mounted key.
  - The host-side path in `.env` (`./secrets/gcp-key.json`, used by the CLI)
    never leaks into the containers.
  - Checked with `docker compose config` both ways in M6.
- **`./secrets:/opt/airflow/secrets:ro`.** The git-ignored folder, mounted
  read-only. If the folder doesn't exist, Docker creates it empty, and
  everything still works with BigQuery off.
- **Permissions.** The containers run as uid 50000, so on Linux the key must
  be readable by that user (RUNBOOK step 4). That is a trade-off on shared
  machines.

## M7: Grafana, the CLI service, and the dashboard password (added 2026-12-23)

### New concepts
- **Compose profiles.** A service with `profiles: ["cli"]` is not started by
  `docker compose up`. It runs only when named:
  `docker compose run --rm pipeline ...`.
- **`condition: service_completed_successfully`.** Wait until a one-shot
  service has *exited with code 0*, not merely started.

### `pipeline-migrate`
It gains `DASHBOARD_DB_PASSWORD: ${DASHBOARD_DB_PASSWORD:?...}`. Compose
refuses to start without it, because Grafana could not log in.

### `pipeline` (profile `cli`)
- The pipeline image with `entrypoint: ["python", "-m", "pipeline"]` and
  every setting the CLI reads, as plain environment variables:
  - Keycloak at `http://keycloak:8080` inside the network;
  - the warehouse at `warehouse-db:5432`;
  - the secrets and the BigQuery settings;
  - the key file mounted read-only.
- **Why it exists:** the Airflow containers have their secrets as Airflow
  Connections (`AIRFLOW_CONN_...`), which only `dags/_shared.py` reads. Running
  the CLI there fails with `missing required settings`.
- Any command: `docker compose run --rm pipeline summaries --days 5`,
  `... bigquery-sync`, `... run --backfill ...`.

### `grafana`
- `image: grafana/grafana:13.4.1`, pinned.
- **Environment:**
  - The admin user and password come from `.env`.
  - Sign-up and anonymous access are off.
  - Usage reporting, update checks, plugin update checks and the news feed
    are all off. A local demo shouldn't call home.
  - `GF_DASHBOARDS_DEFAULT_HOME_DASHBOARD_PATH` makes the dashboard the home
    page.
  - `WAREHOUSE_DB` and `DASHBOARD_DB_PASSWORD` are passed in only so the
    data-source file can expand `${...}`.
- `ports: "3000:3000"` serves http://localhost:3000.
- **Volumes:**
  - provisioning and dashboards from the repo, **read-only**;
  - a named volume `grafana-data` for Grafana's own database (sessions,
    preferences).
- **`depends_on`:**
  - `warehouse-db` healthy;
  - `pipeline-migrate` **completed successfully**, so the role and its
    password exist before Grafana's first query.
- **Healthcheck:** `wget` on `/api/health` (the image has wget and curl).

### What would break if removed
- **The `pipeline-migrate` dependency.** On a fresh start, Grafana could
  query before the role has a password, and panels would show
  authentication errors until a restart.
- **The `:ro` mounts.** Grafana (or someone in the container) could change
  the dashboard files in the repo.
- **The analytics settings.** Grafana would contact grafana.com from a demo
  machine.

### Verified (2026-12-23)
- `docker compose up -d`: migration 005 applied at 09:56:31Z with the
  password set, and Grafana healthy (`/api/health`: database ok, version
  13.4.1).
- Every panel rendered in Chromium (`bench/results/2026-12-23-m7-summaries/`).
