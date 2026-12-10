# `web/next.config.ts`

Next.js build configuration, written in TypeScript (`NextConfig` type gives
autocomplete and catches typos).

```ts
turbopack: {
  rules: {
    "*.css": { loaders: ["@tailwindcss/turbopack"], as: "*.css" },
  },
},
```
- **Turbopack** is Next.js's bundler (the tool that turns our many source files
  into the few optimised files a browser downloads).
- The rule sends every `.css` file through the Tailwind loader first. Tailwind
  scans our components for class names like `text-4xl` and generates only the
  CSS for classes actually used. `as: "*.css"` says the output is still CSS.
- *If removed:* `@import "tailwindcss"` in `globals.css` would not be processed
  and every utility class would do nothing.

The scaffold also enabled two newer Next.js options (`cacheComponents`,
`partialPrefetching`). I removed them in M0: they change how data is cached and
pre-fetched, and we will only turn on features we can explain when a page
needs them (M6).

## M1 changes: the `/api` rewrite (ADR 0021)
```ts
const apiOrigin = process.env.API_ORIGIN ?? "http://localhost:8080";
async rewrites() {
  return [{ source: "/api/:path*", destination: `${apiOrigin}/api/:path*` }];
}
```
- A **rewrite** is a server-side proxy: the browser requests
  `https://site/api/me`; the Next.js server fetches `${API_ORIGIN}/api/me` and
  returns the answer, including `Set-Cookie`. The browser's address bar and
  origin never change.
- `:path*` matches the rest of the path (zero or more segments) and is
  inserted into the destination.
- `??` (nullish coalescing): use the right side if the left is `null` or
  `undefined`.
- `API_ORIGIN` is read on the server only (no `NEXT_PUBLIC_` prefix), so the
  API's real address is never shipped to browsers.
- **Why:** everything is same-origin, so the session cookie is first-party,
  `SameSite=Lax` works, and the Go API needs no CORS. Verified in M1:
  signup through `localhost:3000/api/auth/signup` returned 201 with the cookie,
  and `/api/me` through the proxy returned the user.
