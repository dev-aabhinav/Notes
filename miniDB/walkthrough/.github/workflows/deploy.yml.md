# Walkthrough: `.github/workflows/deploy.yml` (M10, ADR 0038)

```mermaid
sequenceDiagram
    participant CI as ci workflow
    participant D as deploy: image job
    participant R as ghcr.io
    participant V as deploy: vm job
    participant VM as Oracle VM
    CI-->>D: completed, success, on main (workflow_run)
    D->>D: checkout the tested commit, build amd64, start it, query 50,000 orders
    D->>R: build amd64 + arm64, push :sha-<commit> and :latest
    D-->>V: tag
    V->>V: secrets present? (else a notice, and stop)
    V->>VM: ssh (pinned host key): /opt/minidb/deploy.sh ghcr.io/...:sha-<commit>
    VM-->>V: exit 0 (healthy) or 1 (rolled back)
    V->>VM: curl https://<domain>/api/health
```
- **`workflow_run`:** runs after the `ci` workflow completes; the `if` requires success, so a red commit is never
  deployed. `ref: head_sha` builds exactly the commit CI tested, not whatever `main` is by then.
- **`concurrency: deploy` with `cancel-in-progress: false`:** deploys run one after another, never interrupted.
- **Permissions:** `packages: write` only for the image job, using the workflow's own `GITHUB_TOKEN` (no personal token).
- **QEMU + Buildx:** the arm64 image is built by emulation on x86 runners; layer cache in GitHub's cache (`type=gha`).
- **Secrets cannot be tested in a job-level `if`**, so a first step checks `DEPLOY_HOST` and sets an output the other
  steps test. Without secrets the image is still built and pushed, and the run stays green with a notice.
- **`known_hosts` from a secret:** the VM's key is pinned. `StrictHostKeyChecking=accept-new` would trust whatever
  answers the first time (trust on first use), which a network attacker could exploit.
- `environment: production`: deploys appear on the repository's page; approvals can be required later without changes.
- Checked with `actionlint` (no findings).
