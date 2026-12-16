# M7 summary: the web app

Date: 2026-12-16. Repo commits, in order:
- `99dc131`: web data scripts;
- `e25ae0f`: gallery reports and data tests;
- `444db66`: app setup and library code;
- `8457f1f`: pages and components;
- `58ed6db`: CI web job;
- `1ffa431`: docs.

CI is green on all four jobs (Python, live backends, web, Docker).

## What was built and why

The newsroom now has a public reading room. A visitor hands in a draft and its clippings at the counter and gets back the memo, laid out:
- headline numbers;
- the draft with each sentence underlined in the fact-checker's pen (solid = backed, wavy = contradicted, dotted = unknown);
- the fact-checker's slip for whichever sentence they point at;
- the to-do list;
- an archive card for each clipping.

On the wall:
- a binder of past drafts with their real memos (the gallery);
- the editor-in-chief's results chart, copied from the filed test reports (the dashboard).

```mermaid
flowchart LR
    subgraph gen["Generated, committed, tested"]
        A["Pydantic models"] --> B["web/openapi.json"] --> C["api-schema.ts (TS types)"]
        D["eval/results run.json"] --> E["evaluation.json"]
        F["gallery inputs"] -->|real pipeline| G["examples.json"]
    end
    C --> P1["/ check page"]
    P1 <-->|POST /check| API[(API)]
    P4["/checks/[id]"] <-->|GET| API
    G --> P2["/examples (static)"]
    E --> P3["/evaluation (static)"]
```

| Piece | What it does |
|---|---|
| `api/export_openapi.py` | Saves the API's OpenAPI schema; TypeScript types are generated from it |
| `eval/build_dashboard.py` | Test-split metrics with intervals, commit, date and command per row, plus calibration, latency and the "not measured yet" list → `evaluation.json` |
| `eval/build_gallery.py` + `eval/gallery/` | The real default pipeline on 3 constructed and 4 RAGTruth answers (fixed selection rule) → `examples.json` |
| `tests/test_web_data.py` | Fails if any generated file drifts from the API, the runs or the inputs |
| `web/src/lib/` | API client with error kinds, answer segmentation, formatting, data loaders |
| `web/src/components/` | ReportView, HighlightedAnswer, EvidencePanel, SourceCard, FixList, CheckForm, SavedCheckView, two charts |
| `web/src/app/` | `/`, `/examples`, `/examples/[id]` (static), `/evaluation` (static), `/checks/[id]` |
| Tests | Python 246 passed (4 skipped); web 17 (Vitest + Testing Library) |
| CI | Web job: generated types current, `tsc`, Vitest, `next build` |
| Docs | ADR 0033, ARCHITECTURE "Web app (M7)", README status and quick start, web/README |

## Measured results
No new model measurements in M7. The dashboard shows the existing test-split runs, copied by a script.

**Checked by hand:** the pages were driven in a real browser (Playwright) at desktop (1280 px) and phone (iPhone 13) sizes, in light and dark mode. The full flow worked against the real API with Redis and Postgres: example → check → share link → reload; an unknown id gave "expired"; client validation worked.

**What the gallery revealed** (real output, kept as is, M8 material):
- The satire page contains the claim almost word for word, but the whole-page premise (with "all stories are fictional") gave "not enough info"; the sentence alone gives "supported".
- RAGTruth meta-sentences ("Unable to answer based on given passages") are extracted as claims and come out "contradicted".
- A "supported" verdict can rest on a 6% entailment score (threshold 0.05). The UI now flags such verdicts as uncertain.

**Not measured yet:**
- page load times and bundle size;
- accessibility beyond manual checks (no automated audit);
- whether users understand the report.

## Key decisions and trade-offs
- **Thin client** (ADR 0033): no checking logic in TypeScript; one source of truth.
- **Types generated from OpenAPI**: a renamed Python field breaks the build, not the page. The cost is a regeneration step, which tests enforce.
- **Dashboard and gallery as generated, committed JSON, rendered at build time**: they work with no API, every published number changes only through a reviewed commit, and tests catch drift. The cost is that a rebuild is needed after new runs.
- **Gallery chosen by a fixed rule**, with human annotations shown next to our verdicts, including where we disagree.
- **Constructed examples on `.example` domains** with our own texts, so no real publication is imitated.
- **No chart or UI library**: two small charts in HTML and SVG, one colour, a table view, and hover text.
- **Accessibility**: verdicts as icon, word, tint and underline shape; keyboard-selectable claims (span with role=button, not a `<button>`, so text wraps); a skip link and landmarks; `aria-live` for loading.
- **Honest UI text**: "not enough info" now describes what the verifier did, not what the sources say; low-score support is flagged; disclaimers appear in every report and in the footer.

## How to run
```bash
uv run uvicorn api.main:app            # API on :8000 (Redis/Postgres optional)
cd web && npm ci && npm run dev        # site on :3000
npm run typecheck && npm test && npm run build
uv run python -m api.export_openapi && (cd web && npm run gen:types)   # after changing API models
uv run python eval/build_dashboard.py  # after new eval runs
uv run python eval/build_gallery.py    # after pipeline changes (commit code first)
uv run pytest tests/test_web_data.py
```

## 10 interview questions (with answers)

1. **How do you keep the frontend's types in sync with the Python API?**
   - Pydantic models → FastAPI's OpenAPI schema → `web/openapi.json` → openapi-typescript → `api-schema.ts`.
   - A pytest test fails if the JSON is stale, CI fails if the TypeScript is stale, and `tsc` fails wherever the UI uses a field that no longer exists.

2. **Why are the dashboard numbers a committed JSON file rather than an API call?**
   - Every number must trace to a saved run. A script copies them with run folder, commit and command, and a test regenerates and compares.
   - A number changes only through a reviewed commit, and the page works with the API down.

3. **How did you choose gallery examples without cherry-picking?**
   - A rule fixed before looking at results: RAGTruth dev split, manifest order, QA only, the first two flagged by annotators and the first two not.
   - Human-flagged spans are shown next to our verdicts, disagreements included.

4. **Server vs client components: which did you use where?**
   - Server (static HTML, no JS) for the gallery, dashboard and page shells.
   - Client for anything with state or events: the form, the report view (selected claim), and share pages that fetch from the API.

5. **How does claim highlighting work?**
   - The API returns character spans into the original answer. A pure function builds an owner-per-character array, from the claims and the human spans, and cuts pieces where the owner changes.
   - Each claim piece is a keyboard-focusable span that selects the claim.
   - Spans are used, not text search, because duplicates and normalisation break search.

6. **How do you handle API errors in the UI?**
   - One `ApiError` with a kind: validation, rate_limit, busy, not_found, network, server.
   - Each kind has its own message and advice; Retry-After is shown for 429 and 503; a network error points to the examples, which need no API.
   - Cancel uses an AbortController.

7. **What accessibility work did you do?**
   - Verdicts never by colour alone: an icon, a word, and an underline shape.
   - Keyboard selection with role=button, aria-pressed and labels.
   - A skip link and landmarks; `aria-live` loading text; alerts for errors.
   - The charts have a table view and hover text.
   - Not done: an automated audit.

8. **What did testing look like for the frontend?**
   - Vitest + Testing Library: pure functions; components rendered from a *real* gallery report; `fetch` stubbed for error states.
   - Plus a manual Playwright pass at desktop and phone sizes in both themes, which caught two bugs (internal claim ids on source cards, every table row bold) and a misleading "6% confidence, Supported" display.

9. **Why no charting library?**
   - Two small charts: dot-and-whisker and a reliability diagram. About 100 lines of HTML and SVG, with full control over accessibility, dark mode and responsiveness, and no extra dependency.

10. **What would you change for production scale?**
    - Playwright smoke tests in CI against the deployed site (M9).
    - An automated accessibility audit.
    - Bundle-size and load-time measurements.
    - Streaming partial results for long answers.
    - Server-side rendering of share pages for link previews, while keeping them out of search indexes.

## 5 teach-back questions
1. Walk through what happens, file by file, when someone renames `quote` to `evidence_quote` in `groundcheck/report.py`. Where does the build break first, and why is that better than finding out on the page?
2. Explain to a non-engineer what the dot and the line mean on the evaluation page, and what it means that all the RAGTruth lines overlap.
3. The satire example says "not enough info" although the satire page contains the claim. Give two possible reasons, and say which UI wording would have been dishonest and why it was changed.
4. Why is `ReportView` a client component while `/evaluation` is a server component? What would break, or get heavier, if you swapped them?
5. In the reliability diagram, the top bin says 0.98 and is right 0.80 of the time. What does that mean for how the UI should present the "model score"?
