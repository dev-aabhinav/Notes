# `server/package.json`: the API workspace

## What this file is for

Declares the server package: its dependencies and the commands (`scripts`) to run it.

## Key lines

- `"type": "module"`: `.js` files are **ES modules** (`import`/`export`), Node's modern module
  system, instead of CommonJS (`require`). Must match `module: NodeNext` in tsconfig.
- `"main": "dist/server.js"`: the compiled entry point.

### Scripts

| Script | Command | Why |
|---|---|---|
| `dev` | `tsx watch --env-file-if-exists=.env src/server.ts` | runs TypeScript directly (no build) and restarts on file changes |
| `build` | `tsc -p tsconfig.build.json` | compiles `src/` to `dist/` for production |
| `start` | `node --env-file-if-exists=.env dist/server.js` | runs the compiled code |
| `typecheck` | `tsc --noEmit` | type errors only, no output files (src + tests) |
| `test` | `vitest run` | runs tests once (CI); `test:watch` reruns on change |

`--env-file-if-exists=.env` is a **Node built-in** (Node 22+): it loads `server/.env` into
`process.env` if the file exists. That replaces the `dotenv` package, which is one less dependency. In
production there is no `.env` file; Render injects real environment variables.

### Dependencies (runtime)

| Package | Why |
|---|---|
| `express` | HTTP framework (ADR 0004) |
| `mongoose` | MongoDB ODM (ADR 0005) |
| `zod` | validation (ADR 0015) |
| `helmet` | security headers |
| `cors` | CORS headers |

### devDependencies (only for building/testing)

`typescript` (pinned `~6.0.3`, ADR 0003: typescript-eslint doesn't support 7 yet), `tsx`,
`vitest`, `supertest`, and `@types/*` packages, which hold the TypeScript type definitions for libraries
written in plain JS.

`^5.3.0` means "5.3.0 or any later 5.x"; `~6.0.3` means "6.0.3 or later 6.0.x patches only". The exact
installed versions are pinned by the root `package-lock.json`.

## Updated in M5
- Dependency `socket.io` (MIT): the real-time server.
- Dev dependency `socket.io-client`: tests connect real client sockets to a real test server.

## Updated in M7
New dependencies (all MIT):
- `ioredis`: the Redis client;
- `@socket.io/redis-adapter`: Socket.IO across instances;
- `rate-limit-redis`: a Redis store for express-rate-limit.
