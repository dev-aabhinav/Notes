# Walkthrough: `web/vercel.json` (M10, ADR 0013)
Vercel's build settings, in the repository rather than clicked in a UI: `npm ci` (exact lockfile), `npm run build`
(type-check + Vite), output `dist/`. Headers: hashed files under `/assets/` cached for a year (`immutable`: their names
change when their content does), and `nosniff`, `X-Frame-Options: DENY` (no embedding in other sites),
`Referrer-Policy`. The API's address is `VITE_API_URL`, set in the Vercel project and baked in at build time (tested:
the built bundle contained the configured URL). No rewrites are needed: tabs use the URL hash.
