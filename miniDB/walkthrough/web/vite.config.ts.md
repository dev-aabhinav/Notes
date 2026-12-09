# Walkthrough: `web/vite.config.ts` (M8)

- The React plugin (JSX, fast refresh during development).
- **Dev proxy**: requests to `/api` on the dev server (port 5173) are forwarded to `minidb_server` (8080, or
  `MINIDB_API`). The browser then sees a single origin, so no CORS is needed during development. The end-to-end
  tests point `MINIDB_API` at their own server on 18180.
- `test.include`: Vitest's unit tests are `src/**/*.test.ts` (the Playwright specs in `e2e/` are not Vitest's).
- `defineConfig` comes from `vitest/config` so the `test` section is type-checked (the plain Vite type does not
  know it: that was the first type error).
