# `packages/shared/src/index.ts`

The package's **public entry point** (`"exports": { ".": "./src/index.ts" }`
in its `package.json`). Apps write `import { … } from '@medislot/shared'`, never
`'@medislot/shared/src/health.ts'`. Files inside the package can be renamed or
split without touching any app.

Note the `.ts` extension in `export * from './health.ts'`: Node runs these files
directly (type stripping) and needs the real file name. `@medislot/shared` is
found because npm workspaces symlink `node_modules/@medislot/shared` →
`packages/shared`.

M6: also re-exports `admin.ts` and `lab.ts`.
