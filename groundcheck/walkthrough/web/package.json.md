# `web/package.json` (and the other config files in `web/`)

## What it is for
**Analogy.** The supply list and the house rules for the print room that lays out the newspaper's pages.

**Technical.** Node's equivalent of `pyproject.toml`: dependencies and scripts. `package-lock.json` pins every transitive version, like `uv.lock`. `npm ci` installs exactly the lock file and fails if it disagrees, like `uv sync --locked`.

## Dependencies
| Package | Why |
|---|---|
| `next`, `react`, `react-dom` | The framework (routing, server rendering, build) and React itself. The only runtime dependencies. |
| `typescript`, `@types/*` | Type checking; React and Node ship their types separately. TypeScript 5.9 (not 7) because openapi-typescript declares `typescript ^5`. |
| `tailwindcss`, `@tailwindcss/postcss` | Utility-class CSS (`bg-zinc-50 p-4`). v4 runs as a PostCSS plugin with no config file. |
| `openapi-typescript` | Generates TypeScript types from `openapi.json` |
| `vitest`, `@vitejs/plugin-react`, `jsdom`, `@testing-library/*` | Tests: Vitest (a Jest-compatible runner), a fake browser DOM (jsdom), and user-centred queries |

Versions are exact (no `^`), so a fresh install today and in a month gives the same build.

## Scripts
`dev` (hot reload), `build`, `start` (serve the build), `typecheck` (`tsc --noEmit`: check only, Next builds the output), `test` (`vitest run`, once, not watch mode), `gen:types`.

## The other config files
- **`tsconfig.json`**:
  - `strict` turns on all strict checks.
  - `noUncheckedIndexedAccess` makes `array[i]` typed `T | undefined`, so the code must handle "no such element". That is why you see `claims[index]` followed by `if (!claim) return null`.
  - `paths: {"@/*": ["./src/*"]}` lets imports say `@/lib/api` instead of `../../lib/api`.
  - `resolveJsonModule` lets pages `import` the JSON data files.
- **`next.config.ts`**: `reactStrictMode` (React runs some effects twice in development to expose bugs); `poweredByHeader: false` (no "X-Powered-By: Next.js" header; there is no need to advertise the stack).
- **`postcss.config.mjs`**: registers Tailwind's PostCSS plugin. PostCSS transforms CSS at build time, so Tailwind keeps only the classes the code uses.
- **`vitest.config.mts`**: the React plugin (so JSX compiles), the same `@/` alias, `environment: "jsdom"` (tests get `document` and `window`), and test files matching `src/**/*.test.ts(x)`.
- **`.env.example`**: `NEXT_PUBLIC_API_URL`. Anything prefixed `NEXT_PUBLIC_` is compiled *into the browser bundle*, so it must never be a secret (it is just the API address).
- **Git-ignored**: `node_modules/`, `.next/` (build output), `next-env.d.ts` (Next regenerates it), `.env.local`.
