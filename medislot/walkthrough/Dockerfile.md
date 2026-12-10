# `Dockerfile`

## Purpose
Builds **one image** for both backend processes. Default command runs the API;
the worker uses the same image with `node apps/worker/src/main.ts`.

## Block by block
- `FROM node:22-alpine`: start from official Node 22 on a small Linux.
- `ENV NODE_ENV=production`: libraries switch to production behaviour.
- Copy **only `package.json` files + lock file**, then `npm ci`: Docker caches
  each step (layer). Editing a `.ts` file doesn't change these files, so the slow
  install step is reused from cache. Copying source first would reinstall
  everything on every code change.
- `npm ci --omit=dev --workspace=…`: exact versions from the lock file, only
  production dependencies, only the backend workspaces (no React in the image).
- Copy the three `src` folders. **No build step**: Node runs `.ts` directly;
  CI has already type-checked it.
- `USER node`: run as an unprivileged user. If an attacker found a code-execution
  bug, they wouldn't be root inside the container.
- `EXPOSE 4000` documents the port; `CMD` is the default start command.

`.dockerignore` keeps `node_modules`, `.git`, `.env` and the web app out of
the build context: smaller, faster, and secrets can't leak into the image.

## Verified in M0
Built locally, ran with real Postgres/Redis: `/api/health/ready` returned 200
and `whoami` inside the container printed `node`. CI builds it on every push.

## M1 change
`COPY db/migrations db/migrations`: the image carries the SQL files, so a
deploy can run `node apps/api/src/scripts/migrate.ts` with the same image
before starting the API.

## M7 change
`CMD ["node", "apps/api/src/cluster.ts"]`: the entry is the cluster supervisor. With the default `WEB_CONCURRENCY=1` it just imports `server.ts`, so behaviour is unchanged unless the host sets it. The worker command (`node apps/worker/src/main.ts`) is unchanged.

## M8: three ways to run the same image
API only (`CMD`), worker only (`node apps/worker/src/main.ts`), or both
(`node apps/worker/src/all-in-one.ts`, set by render.yaml's `dockerCommand`).
