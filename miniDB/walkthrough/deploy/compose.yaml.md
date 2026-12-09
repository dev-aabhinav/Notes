# Walkthrough: `deploy/compose.yaml` (M10)

**Library analogy.** The branch's floor plan: a guard at the door (Caddy) who checks badges and speaks HTTPS, and
behind him the reading room (the server), which has no door to the street.

- `name: minidb`: a fixed project name, so volume names are stable (`minidb_minidb-data`), which `backup.sh` and
  `restore.sh` rely on.
- **minidb:** the image from `.env` (deploys change only that line); `init: true` (a tiny init process as PID 1 that
  reaps orphans and forwards signals); `stop_grace_period: 30s` for the closing checkpoint; `MINIDB_BEHIND_PROXY=1`;
  `expose` (not `ports`): reachable only from Caddy; `mem_limit: 512m` (measured peak ~22 MB); rotated logs.
- **caddy:** the only published ports, 80 and 443; its certificate state in a named volume (deleting it would make
  Caddy request new certificates, which Let's Encrypt rate-limits).
- `${VAR:?message}`: compose refuses to start with a clear message if `.env` lacks the domain or the dashboard origin.

Tested locally (domain `localhost`, ports remapped): HTTPS/2, redirect from HTTP, CORS, HSTS, live events every 250 ms
through Caddy, the per-address limit seeing the client's address.
