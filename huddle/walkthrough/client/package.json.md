# `client/package.json`: the frontend workspace

| Script | Why |
|---|---|
| `dev` | Vite dev server on 5173 with the `/api` proxy |
| `build` | `tsc --noEmit && vite build`: type-check, then bundle to `client/dist/` |
| `preview` | serve the built files locally to check the production build |
| `typecheck`, `test` | same roles as on the server |

Runtime dependencies: `react`, `react-dom` only (Redux Toolkit, React Router etc. arrive in M4,
when they are used). Dev dependencies: Vite + plugins, Tailwind, Vitest, jsdom, Testing Library, TypeScript.

## Updated in M4
New runtime dependencies (all MIT):
| Package | Why |
| --- | --- |
| `@reduxjs/toolkit` | store, slices, listener middleware, RTK Query (ADR 0016) |
| `react-redux` | `Provider` and the hooks connecting React to the store |
| `react-router` | routing. In v7+ the old `react-router-dom` package was merged into `react-router` |

New dev dependencies (MIT): `msw` (fake API at the network level in tests) and
`@testing-library/user-event` (realistic typing and clicking).

## Updated in M5
New dependency `socket.io-client` (MIT), the browser side of Socket.IO, same major version as the server.
