# `server/Dockerfile`: the API as a container image

## What this file is for
Builds a container image of the API: the compiled JavaScript plus production dependencies, ready
to run anywhere Docker runs. The two-instance stack uses it now; deployment (M8) will use it too.

## Concepts first used here

### Image, container, layer
- **Image:** a read-only snapshot of a filesystem plus a start command. Think of a packed suitcase.
- **Container:** a running process started from an image, isolated from the host. That is the
  suitcase opened in a room.
- **Layers:** each instruction (`COPY`, `RUN`) adds a layer. Docker caches layers: if a layer's
  inputs did not change, it is reused, and the build skips that step.

### Multi-stage build
There are two `FROM` lines, so two stages:
1. **`build`** has everything, including TypeScript and dev tools. It installs all dependencies
   and runs `npm run build` (tsc → `dist/`).
2. **The final stage** starts again from a clean Node image. It installs ONLY production
   dependencies (`--omit=dev`) and copies just `dist/` from the first stage.

The final image has no compiler, no test framework and no source TypeScript. It is smaller and
has less to attack.

### Copy the manifests first (cache trick)
`package.json` and `package-lock.json` are copied and `npm ci` runs BEFORE the source code is
copied. Editing a `.ts` file changes only the later layers, so the slow install step comes from
cache. Only a dependency change reinstalls.

### npm workspaces inside Docker
The lockfile lives at the repository root. So the build context is the repo root, and
`npm ci --workspace server --include-workspace-root=false` installs only what the server needs.
The client's `package.json` is copied too, because npm checks that every workspace listed in the
root manifest exists.

### Not running as root
`USER node` (a user the official image provides) means a bug that lets someone run code inside
the container gives them an unprivileged user, not root.

### HEALTHCHECK
Docker runs `node -e "fetch(.../api/health/ready)"` every 10 s. Compose waits for "healthy"
before starting Nginx, and marks a broken instance unhealthy. There is no curl in the slim image,
and Node's built-in `fetch` does the job.

### The optional CA secret (`--mount=type=secret,id=extra_ca`)
On networks that inspect TLS (company proxies, and the cloud sandbox this was built in), `npm ci`
inside the build fails with "self-signed certificate". A **build secret** is a file mounted only
during one `RUN` step and never stored in a layer. If it is given, `NODE_EXTRA_CA_CERTS` points
npm at it; if not, nothing changes. Found because the first build failed with npm's "Exit handler
never called" after 70 s.

## Block by block
- `# syntax=docker/dockerfile:1` enables BuildKit features such as secret mounts.
- **Build stage:** manifests → `npm ci` → source → `npm run build`.
- **Runtime stage:** `NODE_ENV=production` → manifests → `npm ci --omit=dev` → clean the npm cache
  → copy `dist` → `USER node` → `EXPOSE 4000` → `HEALTHCHECK` → `CMD node dist/server.js`.

## What would break if removed
- Multi-stage: an image several times bigger, with dev tools inside.
- Manifests-first ordering: every code change reinstalls all dependencies, so builds are slow.
- `USER node`: the app runs as root inside the container.
- HEALTHCHECK: Compose would start Nginx before the APIs are ready, and nothing would mark a
  stuck instance unhealthy.
