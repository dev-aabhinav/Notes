# `toxiproxy/Dockerfile` and `proxies.json`

## What these files are for
A small proxy between Keycloak and its database. **Hostel:** a corridor between the gate and the records room. Normally everyone walks through. In a drill we slow it down or lock the door.

## Line by line
- **`FROM scratch`**: an empty image. The program needs nothing else, so there is nothing else to attack or update.
- **`ADD --checksum=sha256:...`**: download, and stop if a single byte differs. *If removed:* a swapped file would be installed without anyone noticing.
- **One stage for `amd64`, one for `arm64`**: `FROM ${TARGETARCH}` picks one, so it works on Intel machines and on Apple's.
- **`USER 65534`**: "nobody". There is no user list in an empty image, so a number is needed.
- **`proxies.json`**: listen on 5432, pass on to `keycloak-db:5432`.

## Why is it always in the path?
If we added it only for tests, we would have to restart Keycloak with another address first. The restart would itself be a fault. The price is a tiny delay all the time.

**postgres_exporter does not use it.** It connects directly to the database. So when the link is closed, `pg_up` stays 1. See `db-blocked`.
