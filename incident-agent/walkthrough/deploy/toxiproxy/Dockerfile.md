# `deploy/toxiproxy/Dockerfile` and `toxiproxy.json`

**Toxiproxy** passes network traffic through and can damage it on request: add delay, cut it off, limit its speed. Keycloak talks to its database through it.

## `Dockerfile`
Toxiproxy's official image is on GitHub's registry, which the machine I built this on could not download from. The official release files were available, so the image is built from those.

- **`ADD --checksum=sha256:...`**: downloads a file and compares its fingerprint. *If the file had been changed,* the build would stop. *Without the checksum,* we would run whatever the server sent.
- **`--chmod=755`**: makes it executable.
- **Two stages, `files-amd64` and `files-arm64`**: one per processor type. Docker sets `TARGETARCH`, and `FROM files-${TARGETARCH}` picks one. The other is not even downloaded.
- **`USER nobody`**: do not run as root. It works because port 5432 is above 1024.

## `toxiproxy.json`
One proxy: listen on 5432 and pass everything to `keycloak-db:5432`. Its name, `keycloak-db`, is what the fault scripts will use.
