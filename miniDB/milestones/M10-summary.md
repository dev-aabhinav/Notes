# M10 summary: deployment

## What was built and why
Everything needed to run miniDB on the internet, for $0, with every push to `main` deployed automatically and a broken
release rolled back by itself.

```mermaid
flowchart LR
    DEV["push to main"] --> CI["ci: build + tests x3 + web"]
    CI -->|"success"| IMG["deploy: build amd64, smoke test, build amd64+arm64, push ghcr.io"]
    IMG --> SSH["deploy: ssh -> deploy.sh (health check, rollback)"]
    SSH --> VM["Oracle Cloud VM: Caddy (HTTPS) -> minidb container -> volume"]
    DEV --> VER["Vercel: builds web/ -> static dashboard"]
```

- **Hosting decision (yours):** Oracle Cloud Always Free, after reading the official pricing pages of Fly.io, Render,
  Railway and Oracle in this session (ADR 0012). The network policy first blocked those pages; a separate personal
  environment allowing only those hosts was created (with your approval) to read them.
- **Image:** two-stage Dockerfile, amd64 + arm64, non-root, data volume, health check (130 MB).
- **Stack:** compose with Caddy (automatic HTTPS, immediate flushing of live events).
- **Scripts:** VM setup, deploy with health-checked rollback, consistent backup and restore.
- **CI:** a deploy workflow after green CI (build, smoke test, push, SSH deploy, public health check); `actionlint` clean.
- **Dashboard:** `web/vercel.json`.
- **Docs:** DEPLOYMENT.md (first deployment step by step, costs, risks, what was and was not tested), RUNBOOK.md,
  ADR 0038, ADR 0012 and 0013 outcomes.

## Verified results
| Check | Result | Where |
|---|---|---|
| Image builds, runs as uid 10001, healthy, seeds in 7 s | yes | local Docker |
| Crash-lab run inside the container | verified, total 20,000 | local Docker |
| `docker stop` = clean shutdown with checkpoint; `docker kill` during a load test = recovery on restart | yes | local Docker |
| Memory use, server (seeding, load test, 6 streams, crash lab) | peak ~22 MB | `/proc/<pid>/status` |
| Stack with Caddy: HTTPS/2, HTTP->HTTPS redirect, HSTS, CORS | yes | local, Caddy's own CA |
| Live events through Caddy | one tick every 250 ms, not buffered | local |
| Per-address session limit behind Caddy | 10 created, 11th refused | local |
| Production dashboard build against the stack (Chromium) | query and crash lab work, no console errors | local |
| `deploy.sh` switch / broken image rolled back (exit 1) | yes | local compose |
| `backup.sh` / `restore.sh` | archive valid; restored data served | local compose |
| Deploy workflow on GitHub (first run, commit 9607239) | image built, smoke test passed, amd64 + arm64 pushed to ghcr.io; SSH step skipped (no VM yet) | GitHub Actions |
| **Not tested:** the Oracle VM, a Let's Encrypt certificate, Vercel, the SSH deploy step | need your accounts | |

## Problems found and fixed
| Problem | How it was found | Fix |
|---|---|---|
| **Idle reclamation risk**: Oracle may reclaim Always Free VMs idle for 7 days (CPU p95, network, memory all < 20%); miniDB uses ~22 MB and little CPU | reading Oracle's official page while writing DEPLOYMENT.md | documented prominently; nothing irreplaceable on the VM (deterministic seed data); rebuild in steps 2-8; no artificial load to game the policy |
| Pricing pages blocked by the session's network policy | fetch failures (DNS / proxy 403) | a personal "miniDB" environment allowing exactly those hosts, approved by you |
| Local Docker builds failed through the sandbox proxy (plain-HTTP apt, unknown CA, `ca-certificates` replacing the bundle) | build errors | a local-only Dockerfile variant; the committed Dockerfile needs none of it |
| `backup.sh` first version passed `tar` to the server's entrypoint and could not write the archive as uid 10001 | reading it before testing | `--entrypoint tar --user <host user>` |
| Docker Hub rate-limited anonymous pulls of Caddy for a while | 429 | retried later; the stack was tested once it pulled |
| A draft claimed facts not on the official pages ("home region cannot be changed", GitHub costs) | re-reading against sources | worded as what the page says / marked not re-checked |

## Key decisions and trade-offs
| Decision | Trade-off |
|---|---|
| Free VM (Oracle) over a container host with a free allowance (Fly.io) | $0 and no card-backed automatic billing; we run the VM ourselves, and an idle free VM may be reclaimed. |
| Caddy in front, plain HTTP inside | TLS and renewal without C++ code; one more container. |
| Build in CI, ship the exact tested image | The VM needs no compiler; the image tag ties production to a commit. |
| SSH deploy with a pinned host key and rollback | Simple and visible in GitHub; needs a deploy key on the VM. |
| Backups by stopping the server for seconds | Consistent without an online-backup feature; brief downtime. |

## What you need to do (in order, DEPLOYMENT.md has every click)
1. Create the Oracle Cloud account (home region chosen at sign-up) and the Ampere VM; open ports 80/443 in the VCN.
2. A domain (or a free `sslip.io` name) pointing at the VM.
3. Run `setup-vm.sh`, fill `.env`, make the GHCR package public, `docker compose up -d`.
4. Import the repository into Vercel (root `web`, `VITE_API_URL`), then put the Vercel URL in `.env`.
5. Add the five deploy secrets to GitHub.

## 10 interview questions (with model answers)

**1. How is miniDB deployed?**
One container on an Oracle Cloud Always Free Arm VM, behind Caddy for HTTPS; the dashboard is a static site on Vercel.
Every push that passes CI is built into an image, smoke-tested, pushed to GitHub's registry, and deployed over SSH with
an automatic rollback if the new server is not healthy within two minutes.

**2. How did you choose the host?**
I measured what miniDB needs (22 MB of memory, 400 MB of disk at peak, an always-on process with a persistent disk), read
the official pricing pages of four providers, and the owner chose a free VM over a free allowance that needed a credit
card with uncapped billing. I documented the trade-off: we run the VM, and an idle free VM may be reclaimed.

**3. What is in your Dockerfile and why two stages?**
A build stage with the compiler builds the two binaries; the runtime stage copies only those onto plain Ubuntu, runs as a
non-root user, keeps data on a volume and has a health check. No compiler in production, a smaller image, and the exec
form of ENTRYPOINT so the server itself receives SIGTERM and checkpoints on shutdown.

**4. How do you make sure a bad release does not stay up?**
CI smoke-tests the exact image (start it, run a real query) before pushing. On the VM, `deploy.sh` switches the image and
waits for Docker's health check; if it fails it restores the previous tag and exits 1, so the workflow fails visibly.
I tested it with an image whose entrypoint is `/bin/false`.

**5. Why Caddy, and what did you have to configure for Server-Sent Events?**
Caddy obtains and renews certificates by itself. Proxies buffer responses by default; `flush_interval -1` sends each SSE
message as soon as the server writes it. I verified ticks arrive every 250 ms through it.

**6. How does the server know a client's real IP behind the proxy?**
Caddy sets X-Forwarded-For and does not pass on a client-supplied value by default; the server trusts only the last entry
and only when told it runs behind a proxy. Tested: the per-address session limit counted the real client.

**7. How do you back up a database that is running?**
I don't copy it while it runs: the data file and log could be from different moments. The backup stops the server for a
few seconds; its shutdown checkpoint flushes everything and truncates the log, so the files are one consistent state.
Restore keeps the current state aside first.

**8. How does the CI deploy authenticate, and what could go wrong?**
A dedicated SSH key stored as a GitHub secret, and the VM's host key pinned in another secret, so the runner refuses a
different machine (no trust on first use). Registry pushes use the workflow's own token with `packages: write`.

**9. What is the biggest operational risk, and what did you do about it?**
Oracle may reclaim an idle free VM. I did not inflate usage to dodge the policy; instead nothing irreplaceable lives on
the VM (the demo data is regenerated deterministically), and rebuilding is scripted and documented.

**10. How do you build an Arm image on x86 CI runners?**
Docker Buildx with QEMU emulation builds both architectures under one tag; the registry stores a manifest list and the VM
pulls the arm64 variant. Only the amd64 image is smoke-tested, which I state openly.

## 5 teach-back questions for you
1. Trace a request from a browser to `/api/query` in production: DNS, TLS, Caddy, the container network, the server, and
   the headers added on the way.
2. What exactly happens, second by second, during `deploy.sh` when the new image crashes at startup?
3. Why does `ENTRYPOINT ["/opt/minidb/bin/minidb_server"]` matter for data safety, compared with the shell form?
4. The VM is reclaimed at 3 a.m. List what is lost, what is not, and the steps to be back online.
5. Why is copying the volume of a running miniDB unsafe even though recovery exists? When would it still be recoverable?
