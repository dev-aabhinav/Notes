# `client/vite.config.ts`: dev server, build and test settings

## What this file is for

Configures Vite (dev server + production bundler) and Vitest (which reads the same file).

## Block by block

```ts
/// <reference types="vitest/config" />
```
A triple-slash directive that loads Vitest's types, so the `test:` key below type-checks.

```ts
plugins: [react(), tailwindcss()],
```
`react()` compiles JSX and enables Fast Refresh (edit a component, see it update without losing
state). `tailwindcss()` generates Tailwind CSS on the fly.

```ts
server: { port: 5173, proxy: { '/api': 'http://localhost:4000' } },
```
**The important part.** The browser only ever talks to `localhost:5173`. Any request whose path
starts with `/api` is forwarded by the Vite server to the Express API on port 4000. From the
browser's point of view the API is **same-origin**, so:
- no CORS needed for REST,
- the refresh-token cookie (M1) is a first-party cookie.
Production mirrors this with a Vercel rewrite (ADR 0011), so dev and prod behave the same way.

*Hostel analogy:* instead of walking to the office in another block, you hand your form to your
own floor's desk, which passes it along internally. As far as you're concerned, the office is on
your floor.

```ts
test: { environment: 'jsdom', setupFiles: ['./src/test/setup.ts'] },
```
`jsdom` is a JavaScript implementation of the browser DOM, so components can render in Node tests.

## Updated in M5
`'/socket.io': { target: 'http://localhost:4000', ws: true }`: forwards Socket.IO requests to the
API, **including the WebSocket upgrade** (`ws: true`). Without it the socket would fall back to
long-polling or fail. The browser still sees one origin in development.
