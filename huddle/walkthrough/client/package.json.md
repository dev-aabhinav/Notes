# `client/package.json`: the frontend workspace

| Script | Why |
|---|---|
| `dev` | Vite dev server on 5173 with the `/api` proxy |
| `build` | `tsc --noEmit && vite build`: type-check, then bundle to `client/dist/` |
| `preview` | serve the built files locally to check the production build |
| `typecheck`, `test` | same roles as on the server |

Runtime dependencies: `react`, `react-dom` only (Redux Toolkit, React Router etc. arrive in M4,
when they are used). Dev dependencies: Vite + plugins, Tailwind, Vitest, jsdom, Testing Library, TypeScript.
