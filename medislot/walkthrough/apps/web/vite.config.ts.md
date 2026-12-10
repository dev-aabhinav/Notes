# `apps/web/vite.config.ts`

**Vite** is the frontend dev server and build tool. `npm run dev:web` serves the
app with instant reload; `npm run build` produces static files in `dist/`.

- `plugins: [react(), tailwindcss()]`: JSX support + fast refresh, and Tailwind v4
  generating CSS for the classes used in the source.
- `server.proxy: { '/api': 'http://localhost:4000' }`: the browser only talks
  to `localhost:5173`; Vite forwards `/api/*` to the API. To the browser it's
  **one origin**, so no CORS configuration is needed and the session cookie
  (M1) is a normal first-party cookie. In production, the frontend host will
  forward `/api/*` to Render the same way (ADR 0006, 0011).

Remove the proxy → `fetch('/api/health/ready')` hits Vite itself, gets the
HTML page back, and Zod's `parse` fails → "API not reachable".

**M6:** the target is `process.env.API_PROXY_TARGET ?? 'http://localhost:4000'`
so the browser tests can run their own API on port 4100 without touching your dev API.
