# `package.json` (root)

- `"private": true`: can never be published to npm by accident.
- `"type": "module"`: `.js`/`.ts` files use `import`/`export` (ES modules),
  the modern standard, instead of `require`.
- `"engines": { "node": ">=22.18.0" }`: the first Node 22 with type stripping
  on by default. Below that, `node src/server.ts` would fail.
- `"workspaces": ["apps/*", "packages/*"]`: **npm workspaces**: one
  `npm install` installs every app's dependencies into one root
  `node_modules`, with one `package-lock.json`, and links
  `@medislot/shared` so apps can import it like a normal package (ADR 0010).
- Scripts: `dev:*` start one app; `lint`, `format:check`, `typecheck`, `test`,
  `build` are exactly what CI runs. `npm run typecheck --workspaces --if-present`
  runs each workspace's own `typecheck` script.

Each app's own `package.json` lists only its dependencies (e.g. only the API
has `express`), so the Docker image can install just the backend ones.
`devDependencies` (types, test tools) are skipped in production with `--omit=dev`.
