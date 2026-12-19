# Tests walkthrough

The test files are explained alongside the code they test:
- `tests/test_schemas.py` → see `walkthrough/groundcheck/schemas.py.md` (edge-case table)
- `tests/test_config.py` → see `walkthrough/groundcheck/config.py.md`
- `tests/test_api_health.py` → see `walkthrough/api/main.py.md`
- `tests/__init__.py` is empty; it makes `tests` a package so test module names cannot clash with library module names.

## pytest concepts used

| Concept | Meaning | Example |
|---|---|---|
| Test function | Any `test_*` function in a `test_*.py` file; a plain `assert` is the check. pytest rewrites asserts to show both sides on failure. | `assert body["status"] == "ok"` |
| `pytest.raises(E)` | Passes only if the block raises `E`. | invalid `Span` must raise `ValidationError` |
| `@pytest.mark.parametrize` | Run one test with several inputs; each is reported separately. | confidence `-0.1` and `1.1` |
| Fixture | A function pytest runs to set up (and tear down) state, injected by argument name. | `monkeypatch`, `tmp_path` |
| `autouse=True` fixture | Runs for every test in the file without being requested. | `_isolated_settings` |
| `monkeypatch` | Temporarily change env vars, attributes or the working directory; undone after the test. | `monkeypatch.setenv(...)` |
| `tmp_path` | A fresh empty temporary directory per test. | used to dodge a real `.env` |
| `yield` in a fixture | Code before `yield` is setup, code after is teardown. | cache cleared before and after |

## Settings in `pyproject.toml`
- `testpaths = ["tests"]`: where to look.
- `addopts = "-q"`: quiet output.
- `filterwarnings = ["error"]`: any warning fails the test run. This is how we caught Starlette's deprecation of `httpx` in M0 and switched to `httpx2` immediately instead of discovering it when it broke.

## Why the type-ignore comments
Two tests deliberately do something illegal (assign to a frozen field, pass an unknown argument) to check that it fails. mypy would rightly reject that code, so those lines carry `# type: ignore[...]` with the specific error code, which keeps every other line strictly checked.

## M1 test files
Each is explained in the walkthrough of the code it tests:
| Test file | Walkthrough |
|---|---|
| `tests/test_text.py` | `groundcheck/text.py.md` |
| `tests/test_metrics.py` | `groundcheck/evaluation/metrics.py.md` |
| `tests/test_bootstrap.py` | `groundcheck/evaluation/bootstrap.py.md` |
| `tests/test_splits.py` | `groundcheck/evaluation/splits.py.md` |
| `tests/test_sources.py` | `groundcheck/evaluation/sources.py.md` |
| `tests/test_datasets.py` | `groundcheck/evaluation/datasets/fever.py.md`, `ragtruth.py.md` |
| `tests/test_word_overlap.py` | `groundcheck/verifiers/word_overlap.py.md`, `majority.py.md` |
| `tests/test_runner.py` | `groundcheck/evaluation/runner.py.md` |

New techniques in M1 tests:
- **Fixture files instead of real data:** tests write tiny JSONL files into `tmp_path` and use `monkeypatch.setattr(module, "raw_path", ...)` so loaders read them. Tests stay fast, offline and deterministic.
- **Fake verifier:** `EchoVerifier` in `test_runner.py` makes the expected metrics computable by hand.
- **Cross-checking against an independent implementation:** our metrics vs scikit-learn on random data.
- **Two real bugs caught by the M1 tests before any result was recorded:** the splitter cut numbered lists ("1." became its own sentence), and the FEVER builder left a file open (Python's `ResourceWarning`, turned into a failure by `filterwarnings = ["error"]`).
- `# type: ignore[import-untyped]` on the scikit-learn import: it ships no type information, so mypy is told to accept it, for that one import only.

## M2 test files
| File | What it pins down |
|---|---|
| `tests/test_llm.py` | Price arithmetic and refusal of unknown models. The client's success path and request shape, checked with a fake SDK object (`SimpleNamespace` responses), so no network and no cost. Every unusable response (refusal, max_tokens, no text, bad JSON, non-object) raises `LLMError` **with the cost still attached** (`@pytest.mark.parametrize` runs one test body over five cases). SDK errors are wrapped. |
| `tests/test_claims.py` | Citation parsing, merging of trailing markers, rule-based spans, the LLM extractor with a `FakeLLM`: spans from our units, invalid items dropped, fallbacks keep cost, no call for an empty answer. Also factory choices. |
| `tests/test_extraction_eval.py` | The covers rule on a hand-worked toy answer, metric arithmetic, and the committed gold file's integrity plus oracle ceiling. |

**Fakes instead of mocks.** `FakeLLM` is a tiny class that records calls and returns a canned `LLMResponse` or raises a canned error. It satisfies the `LLMClient` protocol, so mypy checks it too. That is clearer than patching the SDK with `unittest.mock`.

**A bug the tests caught in M2.** One assertion first checked that `"[1]"` was absent from the prompt line `"[1] The Blue Cafe…"`. But `[1]` there is *our* sentence number, not a citation. The assertion was wrong, not the code, and it now compares the exact line. Tests can be wrong too: read a failure before "fixing" the code.

## M3 test files
| File | What it pins down |
|---|---|
| `tests/test_retrieval.py` | Chunking spans match the source text exactly; `top_k` breaks ties by position; BM25 ranks the obvious passage first; RRF arithmetic by hand; re-ranking only touches the top `depth`; `retrieve()` maps hits back to passages; model specs are pinned to 40-character commits; benchmark helpers (`corpus_id`, gold extraction); the factory builds BM25 without touching any model files and rejects unknown names. |
| `tests/test_retrieval_eval.py` | hit@k needs *every* sentence of a gold set; evidence recall gives partial credit; MRR arithmetic; the summary's latency fields. |

**Fakes again, not real models.** `FakeEncoder` returns hand-made vectors and `FakeScorer` returns fixed scores, so fusion and re-ranking are tested in milliseconds without downloading anything.

**Two gated tests.** One checks every dev gold sentence is in its pool; it is skipped when `data/derived/` is missing (as in CI, which never downloads 1.9 GB). One runs the real ONNX models and is skipped unless `GROUNDCHECK_TEST_MODELS=1`; it checks that the real models put the obvious passage first. (Separately, by hand, the cross-encoder scored the model card's published example at −4.32, matching the documented value: evidence that the ONNX path behaves like the original model. That check is not an automated test.) Locally: 123 passed, 1 skipped.

**A bug mypy caught:** `Hit` was first a `NamedTuple` with a field called `index`, which clashes with the built-in `tuple.index` method. It became a frozen dataclass.

## M4 test files
| File | What it pins down |
|---|---|
| `tests/test_verifiers.py` | Evidence selection (whole when short, top-k in document order when long); the decision rule by hand (thresholds, tie-break, NEI confidence); concat makes one call with the joined premise; max quotes the strongest passage; no evidence → no model call; softmax stability; NLI models pinned with the right label order; the LLM judge (our quote, cleaned reason, exact prompt, out-of-range passage, errors billed and marked); the cascade (escalates only unsure claims, keeps NLI on judge failure); the budget cap. Opt-in: all six real NLI files give the model card's labels. |
| `tests/test_verifier_factory.py` | Factory constants equal `eval/configs/*.json`; paid verifiers refuse without key or in demo mode. |

**Fakes with hand-chosen probabilities.** `FakeNLI` returns a fixed probability row per keyword in the premise, so every expected verdict can be worked out on paper. `Fixed` is a verifier that always returns one result and counts calls, which is all the cascade tests need.

**A test that ties code to evidence.** `test_constants_match_the_recorded_dev_tuning` is unusual: it checks that numbers in code equal numbers in a tuning record. It turns "please remember to update both" into a failing build.

Locally: 146 passed, 3 skipped (the opt-in model tests, which pass with `GROUNDCHECK_TEST_MODELS=1`).

## M5 test files
| File | What it pins down |
|---|---|
| `tests/test_citation_check.py` | All five citation statuses, a citation to a missing id, each source read alone, a contradicting citation listed, answer-level precision and recall by hand, undefined precision with no citations, `binary_scores` by hand, contradicted counts as "does not support", the AttributionBench label mapping (with `raw_path` monkeypatched so no download). |
| `tests/test_credibility.py` | `host_of` edge cases (no scheme, port, malformed); 26 URLs through `classify`, one per rule and per ordering decision; label-aligned suffix matching; the vendored satire list (108 clean, unique entries); `site_of`; satire cues ignore stories *about* satire; byline and date detection (initials, "By clicking", future years); score arithmetic, clamping, neutral 50, metadata, level boundaries; agreement counts sites not pages; the credibility metrics by hand. |
| `tests/test_verifier_factory.py` (M5 change) | `eval/configs/citation.json` agrees with the default verifier's threshold. |

**A bug a test caught (M5):** the byline pattern needed two or more letters per name word, so "By Jane Q. Smith" found no author. Fixed by allowing an initial ("Q."), and by keeping the name on the byline's own line (`[ \t]+`, not `\s+`) so the next line's date cannot become part of the name.

## M6 test files
| File | What it pins down |
|---|---|
| `tests/fakes.py` | `KeywordVerifier` (moved out of `test_citation_check.py`, now shared): it supports or contradicts when the evidence contains a keyword chosen per claim, so every verdict is worked out on paper. |
| `tests/test_pipeline.py` | Claim verdicts and citation statuses; summary numbers by hand; fixes ordered and traceable; weakest sources with reasons; `cited_by` / `supports`; missing, unreadable and weak sources; an unreadable cited source asks for its text; agreement between independent sites reaches credibility; cache hits on a repeat and the 15-claim cap; no claims gives `None`, not 0. |
| `tests/test_fetch_and_cache.py` | HTML to text; robots.txt read once per site; disallow and a 403 robots.txt respected; every rejection explains itself; internal hosts refused without any request; same-host requests spaced (fake clock and sleep); the cache key changes with every input; hits counted and a broken cache backend survived; degraded results not cached. |
| `tests/test_api.py` | Through `TestClient` with fakes: report plus share id; URL-only sources fetched and failures reported; a repeat served from the cache; 422 for invalid requests; 429 with `Retry-After`; `X-Forwarded-For` trusted only when configured; 404 for bad or unknown ids; `/ready`; the paid path records spend and stops at the daily cap; demo mode never builds a paid client; a failed save still returns the report; 503 when busy. |
| `tests/test_backends.py` | The fixed window (fake clock); spend resets each day; store round trip and retention; `connect` falls back fast when nothing listens. One live test against real Redis and Postgres, run only with `GROUNDCHECK_TEST_SERVICES=1` (its own CI job with service containers). |

**Fakes everywhere, real services once.** The API tests never load a model or open a socket: `Services` takes a fake verifier, a fake fetcher opener and in-memory backends. The live backend test is the one place real Redis and Postgres are used, because a fake cannot prove the SQL and Redis commands are right.

**A bug the tests caught (M6).** The first pipeline test failed because "Paris. [1] The cafe…" attached citation 1 to the *next* sentence. The extractor was wrong, not the test. Fixed with a regression test (see "M6 change" in `walkthrough/groundcheck/claims/base.py.md`).

**A slow test that pointed at a real problem.** The fallback test took 5.4 s because `connect` waited for the pool's timeout. That would also delay a real start-up, so the code was fixed: it now makes a direct connection attempt first, and the test takes 0.13 s.

Locally: 243 passed, 4 skipped (opt-in model and live-service tests; the live backend tests pass with the services running).

## M7 test files
| File | What it pins down |
|---|---|
| `tests/test_web_data.py` | Three generated files stay honest: (1) `web/openapi.json` equals the live API's schema; (2) `evaluation.json` equals what `build_dashboard.py --check` regenerates from the saved runs; (3) every gallery report validates as a `CheckReport`, has 3 disclaimers, one source report per input, claim spans that point into *its* answer, human spans in range, constructed inputs identical to `constructed.json`, and was built from a clean tree. |
| `web/src/lib/segments.test.ts` | Splitting an answer for highlighting: no characters lost; earlier claim wins on overlap; spans past the end are clamped; human spans cut inside a claim; empty text. |
| `web/src/lib/api.test.ts` | Error mapping: a FastAPI 422 list becomes "sources → 0: …"; `Retry-After` is read on 429 and 503; a non-JSON 502 page does not crash. |
| `web/src/components/ReportView.test.tsx` | Uses a **real gallery report** as its fixture: every claim is highlighted and focusable; the first is selected; Enter selects another and the evidence panel follows; every disclaimer is on screen; sources say "claim 1", never the internal id "c0". |
| `web/src/components/CheckForm.test.tsx` | Client-side validation messages; a source sends only its active field (URL or text); with `fetch` stubbed, a network failure shows "Could not reach the API" and a link to the examples; a 503 shows "Try again in 7 seconds". |

**Testing Library's idea.** Query the page the way a user perceives it: `getByRole("button", { name: /Claim 2/ })`, `getByLabelText("AI answer")`. A test that finds elements by role and label also checks that screen readers can find them.

**Stubbing `fetch`.** `vi.stubGlobal("fetch", vi.fn().mockRejectedValue(...))` replaces the browser's `fetch` for one test, the same idea as our Python fakes: no network, deterministic, fast. `vi.unstubAllGlobals()` in `afterEach` restores it.

**Two bugs found by looking at the real page** (in a browser via Playwright screenshots, not by a unit test):
- Source cards said "claims c0, c2" (internal ids) while the page numbers claims 1, 2, 3. Fixed, and now covered by a test.
- Every dashboard row was bold, not just the default, because a `<th>` is bold by default and `font-[inherit]` inherited from the wrong place.

Also from the screenshots: a "Supported" verdict with a 6% model score looked contradictory. The panel now explains that the default counts support from 5%.

Locally: Python 246 passed, 4 skipped; web 17 passed.


## M8 test files
- `tests/test_verifiers.py`:
  - `skip_wordless` drops punctuation passages and keeps original positions, and keeps everything when nothing has words;
  - hybrid mode quotes the best single passage, and ignores single-passage contradictions.
- `tests/test_text.py`: `has_words` on sentences, JSON lines, punctuation and one-word text.
- `tests/test_verifier_factory.py`: the opt-in hybrid thresholds match the dev selection run; `evidence.json` records no winner.
- `tests/test_web_data.py` (unchanged) also covers the new dashboard row through `build_dashboard.py --check`.


## M9 test files
- `web/src/lib/api.test.ts`: `resolveApiUrl`, which returns the configured URL, local fallback outside production, and `null` (no API) in a production build.
- `web/src/components/CheckForm.test.tsx`: in no-API mode there is a notice, a disabled submit, no "API:" footer and no `fetch`.
- `eval/smoke_check.py` (run by CI, not pytest): today's code must reproduce the saved RAGTruth dev predictions on 40 claims.
- CI's docker job: the built image, offline, answers `/health` and `/ready` and runs one real `/check`.
- CI's deploy job: the live pages are fetched and their content is checked after each deployment.
