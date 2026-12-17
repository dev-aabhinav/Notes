# `render.yaml`: the API's hosting settings as code

## What this file is for
A **Render Blueprint**. When the owner creates a Blueprint from the GitHub repo, Render reads this
file and creates the `huddle-api` service with these settings. Settings live in git, reviewed
like code, instead of being clicks nobody remembers ("infrastructure as code").

Hostel analogy: instead of telling the new warden verbally how the office is set up, you leave a
written checklist in the office drawer.

## Block by block
- `type: web` — a service that gets a public HTTPS address and receives HTTP/WebSocket traffic.
- `runtime: docker` + `dockerfilePath: ./server/Dockerfile` + `dockerContext: .` — build our own
  Dockerfile (the same image tested locally in M7), with the repo root as context because the npm
  workspace lockfile is there.
- `plan: free` — the only plan we use. Anything paid needs the owner's OK.
- `region: singapore` — closest Render region to India. Can't be changed later.
- `healthCheckPath: /api/health/ready` — Render keeps the old version serving until the new one
  answers 200 here. Readiness pings MongoDB (and Redis if configured), so a deploy with a wrong
  `MONGO_URL` never replaces a working one. This is a **zero-downtime deploy**.
- `autoDeployTrigger: checksPass` — deploy a commit on `main` only after its GitHub checks pass.
  This is how "CD gated on CI" is done for the API. (The older `autoDeploy: true/false` field is deprecated.)
- `buildFilter.paths` — only commits touching `server/**`, the root `package.json`/lockfile or this
  file trigger a deploy. A README change doesn't restart the API (and wake it, and cost a cold start).
- `envVars`:
  - plain values (`NODE_ENV=production`, `EMAIL_PROVIDER=brevo`, `TRUST_PROXY_HOPS=1`) are safe to commit;
  - `sync: false` — "ask for the value in the dashboard when the Blueprint is created". Secrets
    are typed there, never in git. Note: Render only asks once, at creation; later new secrets are
    added by hand;
  - `generateValue: true` — Render makes a random base64 256-bit value (44 characters, passes our
    "≥ 32 characters" rule) for `JWT_ACCESS_SECRET` and `CODE_HASH_SECRET`. Nobody ever sees or
    types them.

## What would break if we removed…
- `healthCheckPath`: a broken deploy would go live and serve errors.
- `autoDeployTrigger: checksPass`: Render's default is `commit`, i.e. deploy every commit even if tests fail.
- `dockerContext: .`: the build would start in `server/` and not find the lockfile.

## Interview line
"The API's hosting config is in render.yaml: Docker build, health check, region, and env var
names, with secrets entered in the dashboard. Render deploys only after GitHub checks pass, and
it switches traffic only when the new instance is healthy."
