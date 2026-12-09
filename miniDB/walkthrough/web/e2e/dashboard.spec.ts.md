# Walkthrough: `web/e2e/dashboard.spec.ts` (M8)

Five tests, one per tab, in a real Chromium against a real server:

| Test | What it proves |
|---|---|
| console | the stream connects ("live"); the schema lists `users`; a lookup returns 42; Ctrl+Enter runs; EXPLAIN shows `IndexScan users_city_age`; a syntax error shows its message and a caret; CREATE TABLE adds it to "Yours"; BEGIN shows the transaction badge and ROLLBACK removes it |
| tree | nodes render; searching 4242 reads 2 pages and finds it; the demo index, after 200 inserts, has height 2 and one internal node (162 keys fit a leaf), and the live feed reports "tree grew a level" |
| buffer pool | exactly 1,024 frames; the log tail shows LSNs |
| crash lab | a real run ends "Verified: total 20,000" and the log says the worker was killed by SIGKILL |
| load test | a 5 s run shows its numbers; the table view has 20 windows; the saved chart links to its results file |

**Locators** are by role and label (`getByRole("button", { name: "Run" })`, `getByLabel("SQL statement")`), the
way a person or a screen reader finds things, so the tests also check that controls are labelled. The first
version used `getByText("users")`, which matched three elements (Playwright's strict mode refuses ambiguity): the
schema list is now addressed explicitly.

**`expect(...).toBeVisible()` waits** (up to a timeout) instead of sleeping: the test is as fast as the app.
