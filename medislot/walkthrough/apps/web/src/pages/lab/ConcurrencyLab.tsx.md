# `apps/web/src/pages/lab/ConcurrencyLab.tsx`

## Purpose
The showcase page. Pick one free slot, fire N (2–500) simultaneous hold
attempts, watch them settle live, and compare the four strategies with real
measured numbers. Verdict: **zero double bookings**, checked in the database.

*Clinic analogy:* 500 people reach the desk at the same second asking for the
last chair of the day. Exactly one gets it; everyone else is told "taken"; then
we open the register and count names on that line.

## Flow
1. **Pick a slot**: doctor select (`/api/doctors?limit=50`), `DateStrip`
   (clinic days), `SlotGrid` of availability. Wait for the doctor list before
   the day buttons exist (the e2e test does the same).
2. **Storm**: strategy (one, or **Compare all four**), N with 100/500 presets
   or a number box (validated 2–500 = `LAB_MAX_REQUESTS`).
3. **Fire** → `startLabRun` streams events:
   - `start` → new live bar (also shows the server's **pool size**: all N start
     at once but Postgres serves them through ~10 connections; the wait counts in latency)
   - `progress` → bar segments by outcome, "37 / 100 answered" (`aria-live="polite"`)
   - `result` → a card + table row per strategy
   - `done` → `finished = true`; only then the verdict shows (never judge half a comparison)
   - `error` → red alert
4. Afterwards the slot grid reloads (the lab freed the slot).

## Outcomes (both refusals are clean 409s for a real user)
- **Won the slot** (exactly 1)
- **Saw it taken**: checked first and found it gone
- **Lost the race at write time**: e.g. optimistic UPDATE matched 0 rows,
  constraint INSERT hit the unique index, serializable aborted after retries
- **Error**: anything else (should be 0)

## Table columns
Won, Saw taken, Lost race, Error, DB attempts (retries), total time, throughput
(req/s), p50/p95/p99 latency (ms), **Double bookings** (from a DB count).
Caption: measured in this run on this server.

## Honesty
- Requests come from load-test patient accounts that can't log in; text says it's load-test traffic.
- The numbers compare strategies on the same server; they are not a capacity claim (M7 is load testing).

## Guests
The API needs a login, so guests see "Log in to run the lab" (any demo account works).

## Why the storm runs in the API, not 500 fetches from the browser
A browser opens ~6 connections per host, so "500 at once" would really be
6 at a time, and the booking rate limit would block it. See ADR 0019.
