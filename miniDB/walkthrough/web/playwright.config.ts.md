# Walkthrough: `web/playwright.config.ts` (M8)

**Library analogy.** A dress rehearsal: open the real building (a fresh `minidb_server`), open the real reading room
(the dev server), and walk a visitor through every room with a checklist.

- `webServer` (two entries): Playwright starts both programs, waits until each URL answers, runs the tests, then
  stops them. The server gets a **fresh data directory** every time (`rm -rf` first), so tests never depend on
  leftovers. Its first start seeds the shared tables (about 6 s), hence the 120 s timeout.
- `workers: 1`: one shared server, and the crash lab and load test allow one run at a time.
- `reuseExistingServer: false`: never test against some other server that happens to be running.
- Ports 18180 / 5174 avoid clashing with a developer's own 8080 / 5173.
