# `apps/web/vercel.json` (M8)

Vercel project config (project Root Directory = `apps/web`).

- `installCommand: cd ../.. && npm ci`: npm workspaces install from the repo root (the web app imports `@medislot/shared`).
- `buildCommand`/`outputDirectory`: `vite build` → `dist`.
- `git.deploymentEnabled: false`: pushing does **not** deploy; CI does, after every check.
- **Rewrites** (checked after real files, top to bottom):
  1. `/api/:path*` → `https://medislot-api.onrender.com/api/:path*`. Vercel
     proxies the request; the browser only ever talks to the Vercel domain →
     **same origin** → the session cookie (HttpOnly, Secure, SameSite=Lax) works with no CORS. Query strings pass through. Proxy timeout 120 s (enough for a ~1 min cold start).
  2. `/(.*)` → `/index.html`: SPA fallback, so a deep link like `/doctors/123` loads the app and React Router shows the page.
- **Headers:** `nosniff`, `X-Frame-Options: DENY` (no clickjacking in iframes),
  a referrer policy; `/assets/*` cached for a year as `immutable` (Vite puts a content hash in those file names, so a new build = new names).
- Checked locally: `vercel build` produced `.vercel/output/config.json` with these routes.

*Clinic analogy:* the front door: the receptionist (Vercel) takes every
visitor; questions for the doctors are carried through the back corridor to the consulting rooms (Render), so visitors never need a second address.
