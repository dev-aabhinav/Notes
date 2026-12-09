# Walkthrough: `deploy/Dockerfile` (M10, ADR 0038)

**Library analogy.** A workshop builds the furniture (build stage, full of tools); only the finished furniture is
shipped to the branch (runtime stage). The branch gets no saws: nothing to misuse, nothing to update.

```mermaid
flowchart LR
    subgraph build["stage 1: build (ubuntu + g++, cmake, ninja, git)"]
        SRC["CMakeLists, engine/, server/"] --> CM["cmake Release, tests and benchmarks off"] --> BIN["minidb_server, minidb_crashlab (stripped)"]
    end
    subgraph run["stage 2: runtime (ubuntu + curl)"]
        BIN --> OPT["/opt/minidb/bin/"]
        U["user minidb (uid 10001)"] --> D[("/data volume")]
        H["HEALTHCHECK curl /api/health"]
    end
```

- **Multi-stage build:** the final image has no compiler or CMake: 130 MB instead of several hundred.
- **Copy order:** only `CMakeLists.txt`, `engine/` and `server/` are copied (and `.dockerignore` keeps the rest of the
  repository out of the build context entirely).
- `strip`: removes symbol tables from the binaries (smaller; stack traces lose function names).
- **Non-root user:** if the server were compromised, the attacker would not be root in the container.
- **Both binaries in one folder:** the crash lab finds its worker next to the server (`/proc/self/exe`, M7).
- `VOLUME /data` + `MINIDB_DATA_DIR=/data`: the database lives outside the image, so a new image keeps the data.
- **`HEALTHCHECK`:** Docker marks the container unhealthy if `/api/health` fails 3 times in a row; `start-period=60s`
  covers the first start's seeding. `deploy.sh` waits for "healthy".
- `ENTRYPOINT` in exec form (`["..."]`): the server itself receives SIGTERM from `docker stop` (with the shell form,
  `/bin/sh` would get it and not pass it on), so the closing checkpoint runs.

## Building locally in this development container
The container's network goes through a proxy that only allows HTTPS and uses its own certificate authority. A
scratch variant of the Dockerfile (not committed) switched apt to HTTPS and trusted the proxy's CA, with `git` told
where the CA is (installing `ca-certificates` had replaced the bundle); CI and a real machine need none of that.

## Edge cases
- First start on a slow VM: the health check allows 60 s before failures count.
- The image is `linux/amd64` + `linux/arm64`; Docker picks the right one on the VM.
