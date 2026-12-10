# M9: Final polish

**Code:** dev-aabhinav/medislot `e451527` · **Tests:** 260 Vitest + 12 Playwright, lint/types/format/build clean, `npm audit` (production deps): 0 findings ·
**Live demo:** not deployed yet (ready; needs the free accounts, see DEPLOYMENT.md).

## What we did and why
- **Reset demo data button** (the brief's M8 asked for one; M8 only had the
  nightly reset): `POST /api/demo/reset`, off unless `DEMO_RESET_BUTTON=on`,
  JSON-only (blocks cross-site form tricks), one press per 10 minutes for the whole site. Footer button with a confirm dialog. Checked in a browser.
- **SYSTEM_DESIGN.md:** requirements, assumptions, consistency table, failure
  modes (Redis, worker, DB failover, duplicates…), scaling limits in order (read
  replicas, connection count, shard by clinic, hot slots, Redis), comparisons with Practo, Calendly, airlines, movie seats.
- **README** rewritten: demo GIF, demo logins, how double booking is prevented
  (sequence diagram), architecture, measured-performance table with a link per number, docs index.
- **Final code review:** no TODO/FIXME, no stray `console.log` in the web app,
  0 production dependency vulnerabilities; found and fixed the CSRF gap in the new reset endpoint.
- **Audit:** all 88 MediSlot commits and all 13 MediSlot-related Notes commits
  authored and committed by Abhinav Tiwari, no trailers or AI attribution in
  messages or files; timestamps are real (all 2026-12-10). The planned
  March–June timeline stays in ROADMAP.md, separate from git history.
- **Notes:** INTERVIEW_PREP.md (pitches, demo script, comparisons, 50 Q&A, resume bullets, 2-week plan).

*Clinic analogy:* the clinic is built; M9 is the inspection walk-through, the
written operating manual (SYSTEM_DESIGN), the brochure at the door (README),
and the staff training binder (INTERVIEW_PREP).

## Key decisions
1. Reset button open to anyone but globally rate-limited: passwords are public, so a login would protect nothing.
2. JSON-only reset to stop cross-site forms (CORS preflight does the work).
3. Same `resetDemo()` for button and nightly job.

## Trade-offs
- A visitor can reset the demo while someone else is using it (at most every 10 minutes).
- SYSTEM_DESIGN comparisons are based on public behaviour of those products, not their internal code; say so in interviews.

## How to run / test
As before (`npm test`, `npm run e2e`). Reset locally: `DEMO_RESET_BUTTON=on` in `.env`, then the footer button appears.

## 10 interview questions
1. **Why does the reset endpoint need no login?** Demo passwords are public, so login protects nothing; the global 10-minute limit is the real control.
2. **How did you stop a hostile site from triggering it?** Require JSON: a cross-site HTML form can't send `application/json` without a CORS preflight, which we never approve.
3. **Why check JSON before the rate limit?** Junk requests shouldn't use up the site-wide budget.
4. **Why does the reset run in one transaction?** A request during the reset sees either all old or all new data, never half.
5. **What happens to queued jobs after a reset?** They carry ids only; handlers re-read Postgres, find nothing, skip.
6. **Name three failure modes and their effects.** Redis down: slower, sessions/logins fail, bookings still correct. Worker dead: late reminders, stalled jobs re-run. DB failover: errors, retries safe via idempotency, check for lost async commits.
7. **What's the first thing to scale and how?** Reads: more API processes, then read replicas for search/calendars; claims stay on the primary.
8. **Why shard by clinic?** Every booking's rows share a clinic, so transactions never span shards.
9. **How is MediSlot different from airline booking?** Airlines overbook on purpose; a clinic chair can't be shared, so MediSlot never overbooks.
10. **How do you know your resume numbers are true?** Each links to a record in bench/results with the command, machine and raw output; anything else is "not measured yet".

## 5 teach-back questions (answer in your own words)
1. Explain to a non-engineer why the reset button doesn't need a password but does need a timer.
2. Pick one row of the SYSTEM_DESIGN failure table and explain why bookings stay correct.
3. Why are read replicas fine for the calendar but not for holding a slot?
4. What would you need to change to shard by clinic, and what becomes harder?
5. Give your 30-second pitch without looking.
