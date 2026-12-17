# `deploy/docker-compose.scale.yml`: two API instances on one machine

## What this file is for
Starts the whole multi-instance setup with one command:
- `api1` and `api2`, built from the same image;
- `web`, which is Nginx plus the built app;
- MongoDB;
- Redis.

It is the local demonstration of ADR 0007 and ADR 0031, and the target of the load test.
Production starts with one instance (ADR 0019).

## Concepts first used here

### YAML anchors (`x-api: &api` and `api1: *api`)
`&api` names a block and `*api` reuses it, so both instances share one definition. Keys that
start with `x-` are ignored by Compose, which makes them a place to keep such shared blocks.

### `depends_on` with `condition: service_healthy`
Compose starts a service only after its dependencies report healthy:
- the APIs wait for MongoDB and Redis;
- web waits for both APIs.

Without it, the APIs would crash on startup while MongoDB was still booting.

### A separate project
`name: huddle-scale` plus different host ports (8080, 27018, 6380) mean this stack runs NEXT to
the development stack without touching its data or ports.

### Ports bound to 127.0.0.1
`'127.0.0.1:6380:6379'` publishes the port only on this machine. MongoDB and Redis have no
password here, so binding them to every interface would expose them to anyone on the same
network, for example campus Wi-Fi.

### Placeholder secrets with `${VAR:-default}`
The JWT and code secrets come from the environment if set. Otherwise a clearly fake
"local-scale-demo" value is used. `NODE_ENV: development` keeps plain HTTP cookies and console
email, because this stack has no HTTPS and no email account. Production mode refuses both.

### `restart: unless-stopped`
A crashed API instance is restarted by Docker. That hid the Redis-outage crash at first, as a
restart loop: an instance cannot start while Redis is down.

## What would break if removed
- The health conditions: start-up races, and APIs exiting before MongoDB is up.
- Separate ports and name: it would clash with the dev stack.
- `REDIS_URL`: each instance would run alone, and messages between instances would be lost.
