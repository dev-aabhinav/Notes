# `server/tsconfig.json` and `server/tsconfig.build.json`

## What these files are for

Tell the TypeScript compiler how to check and compile the server.

## `tsconfig.json` (editor, typecheck, tests)

| Option | Meaning / why |
|---|---|
| `target: ES2023` | emit modern JS; Node 22 supports it, so no down-levelling |
| `module` / `moduleResolution: NodeNext` | follow Node's real ES module rules; relative imports need the `.js` extension |
| `strict: true` | turns on all strict checks, e.g. `null`/`undefined` must be handled explicitly |
| `noUncheckedIndexedAccess` | `arr[0]` has type `T \| undefined`: forces handling "might not exist" |
| `esModuleInterop` | lets `import express from 'express'` work for CommonJS packages |
| `skipLibCheck` | don't type-check `.d.ts` files inside `node_modules` (faster, avoids others' type bugs) |
| `sourceMap` | maps `dist/*.js` lines back to `src/*.ts` in stack traces |
| `types: ["node"]` | only Node's global types; no accidental DOM types like `window` |
| `include` | `src`, `test`, `vitest.config.ts` |

## `tsconfig.build.json` (production build)

`extends` the base, but sets `rootDir: src` and `include: ["src"]`, so `dist/` contains exactly
`src/`'s compiled files (`dist/server.js`, not `dist/src/server.js`) and never tests.
