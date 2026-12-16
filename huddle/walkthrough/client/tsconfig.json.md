# `client/tsconfig.json`

Differences from the server config, and why:

| Option | Why it differs |
|---|---|
| `lib: [..., "DOM"]` | browser code uses `document`, `fetch`, `window` |
| `moduleResolution: "bundler"` | Vite resolves imports, so no `.js` extensions needed (unlike the server, which Node runs directly) |
| `jsx: "react-jsx"` | JSX compiles to the automatic runtime; no `import React` needed in each file |
| `noEmit: true` | `tsc` only type-checks; Vite does the actual compiling/bundling |
| `isolatedModules` | each file must be compilable alone (Vite/esbuild compile file by file) |
| `types: ["vite/client", "@testing-library/jest-dom/vitest"]` | types for `import.meta.env` and DOM matchers |

Vite never type-checks, so `npm run build` runs `tsc --noEmit && vite build`; a type error fails the build and CI.
