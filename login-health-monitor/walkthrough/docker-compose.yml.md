# `docker-compose.yml` (also covers the Dockerfiles and `.dockerignore`)

## What this file is for
Describes five containers and starts them in the right order. **Hostel:** the opening checklist: power first, then the gate, then the guards.

## Concepts
- **Image / container:** a packaged program / a running copy of it.
- **Service name = host name:** inside the Compose network, `keycloak-db` is an address other containers can use.
- **Volume:** storage that survives when a container is replaced.
- **Health check:** a command Docker repeats to learn whether a container is *ready*, not merely started.

## Block by block

**`${KC_DB_PASSWORD:?copy .env.example to .env first}`**: take the value from `.env`; if it is missing or empty, stop with that message. *If we wrote only `${...}`:* Compose would warn and carry on with an empty password.

**`keycloak-db` and `events-db` are separate.** Our queries can never slow down logins, and one can fail without the other.

**`- keycloak-db:/var/lib/postgresql`**: from version 18 the image expects the parent folder. Older tutorials use `.../data`.

**`command: ["start", "--import-realm"]`**: `start` is production mode (`start-dev` relaxes many settings). The realm file is imported only if that realm does not exist yet, so editing the JSON later changes nothing until you run `docker compose down -v`.

**`KC_PROXY_HEADERS: xforwarded`**: believe the `X-Forwarded-For` header. It lets each fake user have an IP address. It also lets any caller lie about theirs, which is why the port is bound to `127.0.0.1` only.

**Keycloak's health check**: the image has no `curl`, so bash opens a network connection itself through `/dev/tcp`.
- We check the **HTTP status 200**, not the text "UP".
- **This was a real bug.** The first version searched for `"status": "UP"`. The reply lists several checks, and one of them said UP while Keycloak as a whole was still starting. The simulator started too early and crashed on a 503.

**`depends_on: condition: service_healthy`**: wait until ready. Plain `depends_on` waits only until the container has *started*.

**`init: true`**: puts a tiny program first in the container that passes on the stop signal. *If removed:* Python ignores that signal when it is process number 1, and every stop takes 10 seconds before Docker kills it.

**`restart: unless-stopped`**: restart after a crash, but not after you stop it on purpose.

## The Dockerfiles
- `COPY requirements.txt` and `pip install` come **before** the code. Docker reuses unchanged layers, so a code edit does not reinstall packages.
- `USER nobody`: if someone breaks into the service, they are not root inside the container.
- `PYTHONUNBUFFERED=1`: log lines appear at once.

## `.dockerignore`
It ignores everything (`*`), then allows two folders. An allow-list is safer: a new secret file is excluded without anyone remembering to add it.

## Added in M2
- **`KC_HTTP_METRICS_SLOS`**: the bucket limits in milliseconds. They are close together around 50 to 250 ms, where logins usually fall, because percentiles are only as exact as the buckets.
- **`KC_DB_POOL_MAX_SIZE: "20"`**: a known maximum, so "nearly full" has a meaning.
- **`mem_limit: 2g`**: Java sizes its heap from the memory it sees. Without a limit it saw the whole machine, and the dashboard showed a heap limit of 11 GB.
- **`node-exporter`** uses `pid: host` and mounts `/` read-only, to see the machine and not its own container.
- **`cadvisor`** needs containerd's socket. Without it, it ran, reported "healthy" and listed no containers.
- **Ports 9090 and 3000** are open to this machine only. Prometheus has no login at all.

## Added in M3
- **`alertmanager`** has a volume, so silences and "already sent" survive a restart. *If removed:* a restart sends old alerts again.
- **`receiver`** writes to the `alert-log` volume.
- **`--web.external-url`**: the address used for links inside alerts. Without it, links point to a container name that your browser cannot open.

## Added in M4
- **`anomaly`** starts after the collector, which creates the tables it reads. `service_started` does not mean the tables exist yet, so the job also waits by itself.

## Added in M5
- **`toxiproxy`** stands between Keycloak and its database. Only `KC_DB_URL` changed: `toxiproxy:5432` instead of `keycloak-db:5432`.
- **Port 8474** controls the proxy. Whoever reaches it can cut off the database, so it is open to this machine only.
