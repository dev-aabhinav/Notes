# `deploy/web.Dockerfile`: the web app served by Nginx

## What this file is for
An image that holds the built React app AND the Nginx that serves it and load-balances `/api`
and `/socket.io` across the API instances. It is used by the two-instance stack.

## Concepts first used here

### Static build, then a tiny server
Vite turns the React code into plain files (HTML, JS, CSS) in `client/dist`. They need no Node at
runtime, just a web server. So stage 1 (Node) builds, and stage 2 is `nginx:1.28-alpine` plus
those files.

### Same origin
The browser loads the app, calls `/api`, and opens `/socket.io`, all on `http://localhost:8080`.
One origin means no CORS question and no `VITE_SOCKET_URL`. Production will look similar through
the web host's `/api` rewrite (ADR 0011).

### `worker_connections` (found by the load test)
Nginx's default allows 1,024 connections per worker process. A proxied WebSocket uses TWO: one
from the browser to Nginx, and one from Nginx to the API. At about 2,000 sockets, Nginx logged
"1024 worker_connections are not enough" and 106 connections failed. The image raises the limit to
10,240 with `sed`, then `grep -q` checks that the line really changed, so the build fails if the
base image's file ever looks different.

## Block by block
- **Build stage:** manifests → `npm ci --workspace client` (with the optional CA secret, as in
  the API Dockerfile) → client source → `npm run build`.
- **Final stage:** raise `worker_connections` → copy `deploy/nginx.conf` over the default site
  config → copy `client/dist` to Nginx's web root.

## What would break if removed
- The `worker_connections` change: connections are refused above about 2,000 sockets.
- Copying `nginx.conf`: the default Nginx site serves files but knows nothing about `/api` or
  WebSockets.
