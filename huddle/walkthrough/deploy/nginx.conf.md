# `deploy/nginx.conf`: the gatekeeper in front of two API instances

## What this file is for
Nginx sits in front of `api1` and `api2`. It does four jobs:
- serves the built web app;
- falls back to `index.html` for app routes, so React Router can handle them;
- spreads `/api` and `/socket.io` across the instances;
- passes the WebSocket upgrade through.

Hostel analogy: the gatekeeper who sends each visitor to block A or block B.

## Concepts first used here

### Reverse proxy and load balancer
A **reverse proxy** receives requests for a site and forwards them to servers behind it. The
browser only ever talks to Nginx. A **load balancer** is a reverse proxy that picks one of several
servers. `upstream api { ... }` lists the servers, and `proxy_pass http://api` sends a request
there.

### Why Socket.IO needs care: long-polling
By default, a Socket.IO client starts with **HTTP long-polling**: a series of separate HTTP
requests that carry a session id (`sid`). The session lives in ONE server's memory. If request 2
goes to the other instance, it answers "unknown session" and the connection fails. Those requests
must stick to one instance.

A **WebSocket** is one long TCP connection. Once it is open, there is nothing to keep together.

### The balancing key (`map` + `hash`)
```
map "$arg_transport:$arg_sid" $balance_key {
    "websocket:"  $request_id;    # new WebSocket with no polling session → spread per connection
    default       $remote_addr;   # anything with a polling session → stick by client IP
}
upstream api { hash $balance_key; ... }
```
- `$arg_transport` and `$arg_sid` are query parameters.
- `hash` picks a server from the key's hash.

So polling requests from one client IP always land on the same instance. Every new WebSocket gets
a random `$request_id`, so WebSockets spread evenly. That is why the load test, run from ONE
machine, still reached both instances: the Redis presence check showed 2,034 / 1,966 sockets at
4,000. Plain `ip_hash` would have sent everything from that one IP to one instance.

### WebSocket upgrade through a proxy
A WebSocket starts as HTTP with the headers `Upgrade: websocket` and `Connection: Upgrade`. Nginx
does not forward those hop-by-hop headers by default. The `$connection_upgrade` map plus
`proxy_http_version 1.1` and the two `proxy_set_header` lines pass them on. `proxy_read_timeout
60s` keeps idle sockets open: Socket.IO pings every 25 s, well inside it.

### X-Forwarded-For
Behind a proxy, every request seems to come from the proxy's IP. Nginx adds the real client IP in
`X-Forwarded-For`, and the API trusts exactly one proxy hop (`trust proxy 1`), so per-IP rate
limits see real IPs.

## Block by block
- Two `map`s: the balancing key and the upgrade header.
- `upstream api`: `hash $balance_key`, servers `api1:4000` and `api2:4000`. These are Compose
  service names, which Docker's DNS resolves.
- `server`:
  - `client_max_body_size 25m`, so image uploads pass;
  - `location /api/` with forwarding headers;
  - `location /socket.io/` with upgrade headers;
  - `location /` with `try_files $uri /index.html`.

## What would break if removed
- The sticky part of the key: polling-mode clients (networks that block WebSockets) get
  "session unknown" errors.
- The per-connection part: everything from one IP lands on one instance, so the load test would
  have tested only one.
- The upgrade headers: WebSockets never open, and clients fall back to polling.
- `try_files`: reloading `/chats/123` gives a 404 from Nginx.

## Gotcha found
Nginx looks up `api1` and `api2` once, at startup. After recreating the API containers (new IP
addresses), restart `web` too, or it keeps sending to the old addresses.
