# `apps/api/src/lib/shutdown-hooks.ts` (M8)

## Purpose
A tiny list of "things to finish before this process exits". `onShutdown(fn)`
adds one; `runShutdownHooks()` runs them all (newest first) and never throws.

*Clinic analogy:* the last receptionist locks the door, but first asks "is
anyone still on a call?" and waits for the assistant to hang up.

## Why it exists
On the free plan the worker lives inside the API process (all-in-one.ts).
`server.ts` and `cluster.ts` own the SIGTERM handler and finish with
`process.exit(0)`. Without hooks, exit would kill the worker mid-job (an
email half-sent). Now: stop accepting HTTP → **await hooks (worker.stop())**
→ close DB/Redis → exit.

## Details
- Module-level array: every importer shares it (Node loads a module once per
  real file path; `@medislot/api/shutdown-hooks` and `./lib/shutdown-hooks.ts` are the same file).
- Newest first: like closing nested resources in reverse order of opening.
- Errors are logged, not thrown: one failing hook must not stop the rest or the exit.
- Safety timers raised to 25 s (Render waits 30 s after SIGTERM before SIGKILL).

## Interview line
"I made shutdown extensible instead of having two SIGTERM handlers race each other to process.exit."
