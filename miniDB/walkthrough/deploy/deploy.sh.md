# Walkthrough: `deploy/deploy.sh` (M10)

```mermaid
flowchart TD
    A["deploy.sh NEW"] --> P["docker pull NEW"] --> S["set MINIDB_IMAGE=NEW in .env"] --> U["docker compose up -d (recreates minidb)"]
    U --> W{"healthy within 120 s?"}
    W -->|"yes"| OK["prune old images, exit 0"]
    W -->|"no"| R["print the logs, set MINIDB_IMAGE=OLD, up -d, exit 1"]
```
- The health state comes from Docker's `HEALTHCHECK` (`docker inspect ... .State.Health.Status`).
- Tested: switching between two images; a deliberately broken image (entrypoint `/bin/false`) was rolled back, the
  server came back healthy on the previous image, and the script exited 1 (so the workflow shows a failed deploy).
