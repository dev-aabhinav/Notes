# M9 summary: deployment

Date: 2026-12-19. Repo commits, in order:
- `e8696ca`: models baked into the image, `$PORT`.
- `86a0ae1`, `1b53396`, `6f40fc8`: container footprint benchmark and two fixes to it.
- `9efec1c`: web no-API mode.
- `f141563`: footprint results.
- `9fee7a1`: CI/CD (eval smoke test, offline image health check, Vercel deploy job).
- `b72b48d`: docs (ADR 0035, DEPLOYMENT.md, runbook, demo GIF).

CI is green on all six jobs. The deploy job reports "skipped" until the Vercel secrets are added.

## What was built and why

**Desk analogy.** The newsroom was ready to open a public reading room, but renting an office for the fact-checkers costs money. The owner chose $0. The reading room opens with the archive: finished example memos and the scorecard. The fact-checkers' desk is fully packed and tested in its moving box (the Docker image), and a sign at the counter says where to find them (run it locally).

Steps:
1. **Measure first.** The production image was built with both default models inside, then measured with real Postgres and Redis:

   | Measure | Value |
   |---|---|
   | Image | 910 MB |
   | `/ready` | 2.2 s |
   | Memory after start | 665 MiB |
   | Peak memory over 30 real checks | 679 MiB |
   | Latency per check | 0.86 s mean |

   Resident memory inside the container (`RssAnon` ≈ 660 MiB) confirmed the figure is real. Turning off ONNX graph optimisation would cut about 240 MiB but changes model scores, so it was rejected.
2. **Price check** (2026-12-19). 512 MB free tiers cannot run it. The cheapest standard fit is a 1 GB container at about $6.70/month. Postgres, Redis and the website can be $0.
3. **The owner's decision: $0, no live API.** The website deploys as a static build; the check page says plainly that checking is off and how to run it locally.
4. **CI/CD:**
   - an eval smoke test: today's code must reproduce the saved RAGTruth dev predictions;
   - an offline health check of the real image;
   - a deploy job that runs only when everything is green, then checks the live pages.

```mermaid
flowchart LR
    M["measure image<br/>679 MiB peak"] --> P["prices<br/>512 MB free: no<br/>1 GB: ~$6.70/mo"]
    P --> O["owner: $0"]
    O --> W["website: Vercel Hobby<br/>no-API mode"]
    O --> I["API image: built + checked in CI<br/>DEPLOYMENT.md for later"]
    W --> CD["deploy-web after all CI green<br/>+ live page checks"]
```

## Decisions
- **Bake models into the image** and set `HF_HUB_OFFLINE=1`. There is no download at start, it works with no network, the model bytes are fixed per release, and a broken model fails the build.
- **Keep the model's behaviour identical to what was evaluated.** The memory trick was rejected because it changes scores.
- **No-API mode is decided at build time** (`NEXT_PUBLIC_API_URL` unset in a production build). The site says what is off instead of showing connection errors.
- **The smoke test allows tiny float differences** (≥ 95% labels, median gap < 0.01). CPUs differ; real changes are still caught. On GitHub, 40 of 40 labels matched.
- **The deploy job skips itself without secrets** rather than failing. No secrets live in the repo.
- **The demo GIF was recorded locally** with the API running and labelled as such, because the $0 site cannot run new checks.

## What is not done (and why)
- **Live URL: none yet.** It needs the owner's Vercel account and three GitHub secrets (DEPLOYMENT.md, about 10 minutes). Nothing in this sandbox can create accounts.
- **No hosted API, Postgres or Redis:** the owner chose $0.
- **Throughput under concurrent load:** not measured.
- **The repository link on the site** points to the groundcheck repo, which is still private. Make it public before sharing the site.

## How to run
```bash
docker compose up --build                                   # full checker locally
uv run python bench/container_footprint.py --image <tag>    # measure an image
uv run python eval/smoke_check.py                           # the CI smoke test
cd web && npm run build && npm start                        # the $0 site (no API)
```

## 10 interview questions and answers

1. **How did you choose where to host?**
   I measured first: 679 MiB peak memory over 30 real checks, checked from inside the container. That ruled out 512 MB free tiers. Then I compared that month's prices. The cheapest real fit was a 1 GB container at about $7 a month. The owner chose $0, so the site ships with pre-computed results and the API stays a tested image.

2. **Why not just make it fit in 512 MB?**
   The only big saving was turning off ONNX graph optimisation. That changed the model's scores slightly, so every published evaluation number would stop describing what runs. I would rather pay or not host than serve a model I have not measured.

3. **Why bake models into the Docker image?**
   Containers start ready (2.2 s), need no network, and cannot pick up different model bytes later. The build also runs one real check, so a broken model fails the build, not a user's request.

4. **What does the eval smoke test protect against?**
   Silent behaviour changes: a refactor that changes retrieval, chunking or thresholds would make the dashboard lie. CI re-runs the default verifier on 40 RAGTruth dev claims and compares with the saved predictions. It uses dev only, never test.

5. **Why tolerances instead of exact equality?**
   Different CPUs can use different ONNX kernels and give slightly different floats, so a claim exactly on a threshold could flip. Requiring 95% label agreement and a median confidence gap under 0.01 ignores that noise but catches any real change. On GitHub's machines it matched 40 of 40.

6. **How do you stop a broken build from being deployed?**
   The deploy job `needs` all five check jobs and runs only on pushes to main. After deploying it fetches the live pages and checks their content. Rollback is Vercel's "Promote to Production" on the previous deployment.

7. **How are secrets handled?**
   They are never in the repo. The Vercel token, org and project ids are GitHub Actions secrets. The job checks for the token and skips itself with a message if it is missing. API secrets for a future host go in that host's secret store; `.env.example` has only placeholders.

8. **What is the difference between /health and /ready?**
   `/health` says the process is up and touches nothing, so a restart loop cannot be caused by a slow database. `/ready` loads the verifier and reports whether Redis and Postgres are real or in-memory fallbacks, plus today's spend.

9. **What does a visitor see on the $0 site?**
   The examples gallery with real pipeline output next to human annotations, and the dashboard. The check page shows the form with a notice that checking needs the API, and how to run it. Submit is disabled, and the example picker opens saved reports. Nobody gets a connection error.

10. **What would you do to turn the API on?**
    Re-check prices. Create free Postgres and Redis. Deploy the same image to a 1 GB host with secrets for the URLs, CORS origin and proxy trust, keeping demo mode on. Check `/ready`. Then set `NEXT_PUBLIC_API_URL` in Vercel and redeploy. No code change is needed.

## 5 teach-back questions
1. Using the newsroom picture, explain the difference between the reading room (website), the moving box (image) and the desk (running API), and what the owner's $0 choice means for each.
2. Walk through the Dockerfile from `uv sync` to `CMD`. Where do the models come from, why does `HF_HUB_OFFLINE` matter, and why does the CMD use `sh -c` with `exec`?
3. Explain how `container_footprint.py` measures memory, why I also checked `RssAnon`, and what the measurement cannot see.
4. Draw the CI graph and explain how `deploy-web` decides whether to run, and what it checks after deploying.
5. Explain `resolveApiUrl` and how a production build ends up in no-API mode. What changes for the check page, share pages and example pages?
