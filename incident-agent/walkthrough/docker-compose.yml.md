# `docker-compose.yml`

Describes ten containers, how they find each other and in which order they start. This is the hospital building: the patient (Keycloak and its database), the monitors, and a hidden corridor for the actors.

## Ideas used everywhere
- **Service name = host name.** On the `demo` network, `keycloak` can be reached as `http://keycloak:8080`. Docker runs a small DNS server for this.
- **`"127.0.0.1:8080:8080"`**: your machine's port, then the container's port. *Without `127.0.0.1`,* Docker opens the port to your whole network. Prometheus and Loki have no login, so anyone nearby could read them. A test checks this.
- **`${KEYCLOAK_DB_PASSWORD:?run python3 scripts/init_env.py}`**: taken from `.env`. `:?` means "stop with this message if it is empty". *Without it,* Compose would only warn and use an empty password.
- **`:ro`**: the container can read the file but not change it.
- **`healthcheck` and `depends_on: condition: service_healthy`**: "started" is not "ready". *Without them,* Keycloak would try to connect before PostgreSQL accepts connections.

## The watched system
- **`keycloak-db`**
  - The volume is at `/var/lib/postgresql`. PostgreSQL 18 images moved it; older guides say `/var/lib/postgresql/data`.
  - `create-metrics-user.sh` runs once, when the database is first created.
- **`toxiproxy`**
  - Sits between Keycloak and the database, so a fault can slow or cut the connection.
  - `aliases: [postgres]` gives it a second name. *Without it,* Keycloak's errors would mention "toxiproxy" and the agent would know the answer (ADR 0019).
  - Port 8474 is its control port, used by the fault scripts in M2.
- **`keycloak`**
  - `start --import-realm`: production mode, and load `demo-realm.json` if the realm does not exist yet.
  - `KC_DB_URL: ...//postgres:5432`: this is the proxy, not the database.
  - `KC_DB_POOL_MAX_SIZE: "20"`: a **connection pool** keeps open connections ready for reuse, because opening one is slow. If all are busy, requests wait. Twenty is small on purpose.
  - `KC_HTTP_POOL_MAX_THREADS: "200"` (added in M2): a **thread** handles one request at a time. The default is 50, and the metrics page uses the same threads. With the network cut, 50 waiting logins used them all, and Prometheus could not read anything. The evidence vanished when it was needed most. More threads delay that moment; they do not remove it.
  - `KC_PROXY_HEADERS: xforwarded`: take the client's address from the `X-Forwarded-For` header. *Without it,* every login would come from the simulator's address, and a brute-force attack from one address would be invisible.
  - `KC_HTTP_METRICS_HISTOGRAMS_ENABLED`: *without it,* there are no buckets and p95 cannot be calculated.
  - `KC_LOG_CONSOLE_OUTPUT: json`: one line per event. A normal Java stack trace is 50 or more lines, and Loki would store each as a separate entry.
  - `restart: on-failure` (added in M2): Docker starts Keycloak again when it crashes or runs out of memory, but not after an explicit stop or kill. That is what makes "killed again and again" possible.
  - `mem_limit: 1g`: *without it,* Keycloak could take all the machine's memory, and there would be no limit to compare usage with.
  - **The health check** speaks HTTP by hand through bash's `/dev/tcp`, because the image has no curl. It reads only the first line and looks for ` 200 `. *If it searched the body for "UP",* it would pass while Keycloak is DOWN, because the body lists several checks and some of them stay UP.
- **`simulator`**: waits until Keycloak is healthy.

## Monitoring
- **`postgres-exporter`**: turns PostgreSQL's statistics into Prometheus metrics. It connects **directly**, not through the proxy. That gives a useful clue: if this one reaches the database and Keycloak does not, the network between them is broken.
- **`cadvisor`**
  - Measures CPU, memory and start times of containers from outside.
  - `--containerd=...`: *without it,* it reported "healthy" and saw no containers (ADR 0021).
  - `privileged: true`: gives it nearly full access to the host. Acceptable only for a local demo.
- **`prometheus`**: `retention.time=7d` deletes old data after a week.
- **`alertmanager`**, **`loki`**: see their own pages.
- **`agent-db`** (M3): a second PostgreSQL, for the agent. It sits in its own network `agent`, so nothing in the watched system can reach it.
- **`app`** (M3): the web service. It is in both networks. It has **no** Docker socket. It does **not** wait for Keycloak at the start: an agent for outages must also start during one.
- **`chat`** (M7): prints the messages of the agent. `init: true` adds a tiny first process that passes the stop signal on. *Without it*, stopping would take ten seconds.
- **`secrets:`** (M3): Alertmanager can read its password only from a file. Compose takes the value from `.env` and shows it to the container as `/run/secrets/webhook_secret`. *If we wrote it into `alertmanager.yml`,* it would be in git.
- **`alloy`**: `--server.http.listen-addr=0.0.0.0:12345` lets Prometheus read its metrics, which by default only Alloy itself can reach. It mounts Docker's socket to read logs. `:ro` protects only the socket *file*. A program can still send any command through it, so this is powerful access.

## `volumes`
Named volumes survive `docker compose down`. With `down -v` they are deleted.
