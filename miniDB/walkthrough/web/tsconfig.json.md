# Walkthrough: `web/tsconfig.json` (M8)

TypeScript's settings. Vite does not type-check (it only strips types, for speed); `tsc --noEmit` does, in
`npm run build` and in CI.

- `strict: true`: the important one. `null` and `undefined` must be handled explicitly; no implicit `any`.
- `noUnusedLocals`, `noUnusedParameters`: dead code fails the build, like `-Wall -Werror` for C++.
- `moduleResolution: "bundler"`: resolve imports the way Vite does.
- `jsx: "react-jsx"`: `<div>` compiles to function calls without importing React in every file.
- `isolatedModules`: every file must compile on its own (Vite compiles file by file).
- `types: ["vite/client", "node"]`: `import.meta.env` (Vite) and `process` (in the config files, which run in Node).
