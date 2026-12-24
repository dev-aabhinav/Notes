# `deploy/vm/setup.sh` and `deploy/vm/cloud-init.yaml`

## What they are for
- **`cloud-init.yaml`** is pasted into the Oracle console when the VM is
  created. At first boot it installs git, clones the repo and runs
  `setup.sh`, logging to `/var/log/auth-events-setup.log`.
- **`setup.sh`** turns a bare Ubuntu 24.04 machine into the running demo.
  It is safe to run again later to update.

**Plain English.** The new building comes with an instruction card taped
to the door (cloud-init). The first person in follows it:
1. get the tools (Docker);
2. fetch the plans (git clone);
3. cut the keys inside (make_env);
4. put up the building (compose up).

Only the notice board faces the street. The office doors open only from
inside, through the back corridor (SSH).

```mermaid
sequenceDiagram
    participant O as Oracle console
    participant VM as New VM (first boot)
    participant GH as GitHub (public repo)
    O->>VM: create, with cloud-init.yaml
    VM->>VM: apt: git
    VM->>GH: git clone main
    VM->>VM: setup.sh: docker.io + compose, log cap
    VM->>VM: make_env.py: secrets made here
    VM->>VM: docker compose up -d --build
    Note over VM: Grafana 0.0.0.0:3000 (read-only, no login)<br/>everything else 127.0.0.1
```

## Concepts
- **cloud-init**: the standard first-boot agent on cloud Linux images. It
  reads "user data" (`#cloud-config` YAML) and runs it once.
- **Idempotent script**: running it twice gives the same result as once.
- **`set -euo pipefail`**: stop on any error (`-e`), on an unset variable
  (`-u`), and when any command in a pipe fails (`pipefail`).
- **Published port vs firewall**: Docker publishes a port with its own
  iptables (NAT) rules, which are evaluated *before* ufw's rules. So "ufw
  deny 8080" does not protect a container published on `0.0.0.0:8080`. The
  bind address does.

## Block by block (`setup.sh`)
- **Settings**: `REPO_URL`, `BRANCH`, `APP_DIR` have defaults but can be
  overridden. The local test used them to clone from the working copy into
  a scratch folder.
- **`has_systemd`**: checks `/run/systemd/system`.
  - Not `systemctl is-system-running`: that exits non-zero while the
    system is "starting" or "degraded", which is exactly when cloud-init
    runs.
  - It would have silently skipped the Docker restart, so the log cap
    wouldn't apply until a reboot.
- **1. Docker**: `docker.io` and `docker-compose-v2` from Ubuntu's own
  archive (Docker 29.1, Compose 2.40 on 24.04), with no third-party
  repository or key to trust. Skipped if Docker and Compose already work.
- **Log cap**: writes `/etc/docker/daemon.json` (json-file logs, 10 MB × 3
  files per container), only if none exists, then restarts Docker. A demo
  left running for weeks can't fill the disk with logs. The file passed
  `dockerd --validate`.
- **2. Code**: clone the first time; later `fetch` and `merge --ff-only`.
  If the VM's copy has its own commits, or edited files that the update
  touches, git refuses and the script stops (`set -e`) instead of mixing
  changes.
- **3. `.env`**: `make_env.py` with four overrides: Grafana on `0.0.0.0`,
  anonymous viewing on, login form off, basic auth off. Everything else
  stays on 127.0.0.1 (the compose default).
- **4. Start**: `docker compose up -d --build`. The DAGs are unpaused and
  the simulator seeds its 600 synthetic people.

## Compose changes that go with it
- Ports read `${PUBLISH_ADDRESS:-127.0.0.1}:8080:8080` (also 8081 and 5433),
  and Grafana reads `${GRAFANA_PUBLISH_ADDRESS:-127.0.0.1}`.
- Grafana's `GF_AUTH_ANONYMOUS_ENABLED`, `GF_AUTH_DISABLE_LOGIN_FORM` and
  `GF_AUTH_BASIC_ENABLED` come from `.env`. The anonymous role is fixed to
  `Viewer`, and the version is hidden.

## Verified (local copy of the VM setup, 2026-12-24, Compose 2.40.3)
- Only Grafana was published on 0.0.0.0.
- An anonymous visitor got the dashboard, and Explore redirected away.
- Admin and write APIs returned 403.
- Logging in with the **real** admin password got the same refusal as a
  wrong one (`auth.client.notConfigured`).
- The data source API showed only that a password is set, never the value.
- The fresh stack seeded 600 people, and its 08:15 run loaded 867 events.
- `cloud-init.yaml` passed `cloud-init schema`.
- Both images built for arm64 under QEMU.

**Not verified**: a real Oracle VM. **Not measured yet**: setup time and
resource use there.

## What breaks if you remove things
- Without the log cap, the disk slowly fills.
- Without `--ff-only`, local edits get merged silently.
- Without the 127.0.0.1 defaults, the Keycloak and Airflow admin consoles
  face the internet even with a firewall.
- Without `make_env.py` refusing to overwrite, a re-run locks the stack out
  of its databases.
