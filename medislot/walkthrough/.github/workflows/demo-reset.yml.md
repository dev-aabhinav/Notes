# `.github/workflows/demo-reset.yml` (M8)

- `schedule: '30 21 * * *'`: cron is in **UTC** on GitHub; 21:30 UTC = 03:00 IST.
- `workflow_dispatch`: a "Run workflow" button for a reset on demand.
- Same `concurrency` group as deploys: never reset in the middle of a migration.
- Skips cleanly when secrets aren't set. Runs `npm run demo:reset` with the confirmation phrase.
- Gotcha: GitHub pauses scheduled workflows after 60 days with no repo activity (RUNBOOK covers it).
