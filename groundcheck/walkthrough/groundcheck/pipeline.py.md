# `groundcheck/pipeline.py`: the whole check, end to end

## What this file is for
**Analogy.** One draft goes all the way round the desk. The red pen underlines the claims. For every claim, the fact-checker reads every archive page *on its own*. The archivist writes a card for each page. Then the editor-in-chief writes the memo: a headline number, sentence-by-sentence verdicts, the weakest pages, and a to-do list for the reporter.

**Technical.** `Checker(extractor, verifier, cache=None, max_claims=15).check(answer, inputs)` takes the answer plus a list of `SourceInput` and returns a `CheckReport` (see `report.py.md`). It is plain library code with no HTTP, so tests and the benchmark call it directly. The API wraps it.

```mermaid
flowchart LR
    A[answer] --> E["extract claims<br/>(rules; LLM in paid mode)"]
    E --> CAP["keep first 15"]
    CAP --> V["for each claim × each readable source:<br/>verify (cached)"]
    S[sources] --> V
    V --> AG["aggregate → claim label"]
    V --> CS["citation status"]
    V --> AGR["agreement between sites"]
    AGR --> CR["credibility per source"]
    AG --> R["Summary, weakest sources, fixes"]
    CS --> R
    CR --> R
```

## The key decision: one verification per (claim, source)
Each pair is verified **once**, and that one result feeds three things:
1. the claim's overall verdict (`aggregate`),
2. its citation status (`check_claim` from M5),
3. the agreement signal for credibility.

Reading each source alone is required to judge citations (ADR 0028). Reusing those results for the overall verdict avoids a second "all sources together" pass, which would double the model calls. **Trade-off (ADR 0030):** a claim that needs two sources *combined* ("born in 1950 [1] in Lyon [2]") is not seen as supported, because no single source has both facts. The benchmarks (M4) measured verdicts with all evidence together, so the product's verdict is not exactly the benchmarked one. EVALUATION.md now says so.

## Block by block
- **`SourceInput(source, fetch_error)`**: a source as the API received it. When a URL could not be fetched, the text is empty and `fetch_error` explains why. The source still appears in the report.
- **`MAX_CLAIMS = 15`**: cost is claims × sources verifications. With 5 sources that is at most 75 calls. Extra claims are dropped *with a note* in `meta.notes`, never silently.
- **Per-request `CachingVerifier`**: the shared cache lives for the whole process, but a new wrapper is made for each check. Its hit and miss counts therefore describe *this* check only (`meta.cache_hits`).
- **Extraction fallback**: if the LLM extractor fell back to rules, the reason goes into `notes`.
- **`readable`**: sources with empty text are skipped for verification. Verifying against nothing can only say "not enough info", and that would cost a model call.
- **Cost**: the extraction cost plus every verdict's cost. Cached verdicts cost 0 (see `cache.py.md`).
- **Verifier fallbacks**: deduplicated and sorted into `notes`, so the report says, for example, "LLM judge failed; NLI verdict kept".
- **`Summary`**:
  - `groundedness` = claims that *some* source supports ÷ claims.
  - `citation_precision` = cited sources that support their claim ÷ citations.
  - `citation_recall` = supported claims whose citation is `correct` ÷ supported claims.
  - Each is `None` when its denominator is 0. "Undefined" is not "0%".
- **Three disclaimers** are attached to every report: grounding (not truth), citation estimates, credibility. A client cannot "forget" them.

## `aggregate(verdicts)` → (label, confidence, evidence)
1. If any source supports → **supported**, with the most confident supporter as the evidence.
2. Else, if any source contradicts → **contradicted**.
3. Else → **not enough info**, with the *lowest* confidence among sources (the least sure "nothing here"). If there was nothing to read at all, the confidence is 1.0.

Why support wins over contradiction: the question is "is this claim backed by the sources?" When one source backs it and another contradicts it, the claim *is* backed, and the disagreement becomes a separate fix (`sources_disagree`) rather than being hidden by a majority vote.

## `_source_reports`
- Agreement is computed only for **URL sources**, and only when there are **at least 2 distinct sites**. Pasted text has no knowable origin, so it cannot count as an independent site.
- Credibility comes from `score_source` (M5). Each source also lists `cited_by` (the claims citing it) and `supports` (the claims it backs).

## `weakest_sources` (up to 3)
A source is weak when it has a concrete problem:
- it was unreadable,
- its credibility level is low, or
- it is cited for claims it does not support.

Sources are sorted by number of problems, then by lowest score, then by id, so the order is deterministic. Each comes with its reasons in words.

## `fixes`: a to-do list, most serious first
| Rank | Kind | When |
|---|---|---|
| 0 | `contradicted` | claim's label is contradicted |
| 1 | `sources_disagree` | supported, but some source contradicts |
| 2 | `missing_source` / `wrong_source` | cites "[4]" with no source 4 / cites a source that does not back it while another does |
| 3 | `unreadable_source` / `unsupported_citation` | the cited source could not be read / was read and does not back the claim |
| 4 | `no_support` | uncited, and nothing backs it |
| 5 | `add_citation` | uncited, but a source backs it |
| 6 | `weak_support` | backed only by low-credibility sources |

Each rule reads only fields that are already in the report, so every fix can be traced to a line of the report (an interviewer's favourite "how do I trust this?" question). The sort is stable, so within one rank the fixes stay in claim order. An unreadable cited source gets "paste the text" rather than "this source does not back it": we never read it, so we cannot say that.

## Interview line
"One verification per claim–source pair feeds the verdict, the citation status and the agreement signal. Support wins, disagreements become fixes, and every fix is traceable to a field in the report."

## Tests (`tests/test_pipeline.py`)
These use the `KeywordVerifier` fake (in `tests/fakes.py`), so every verdict can be worked out on paper:
- verdicts and statuses;
- summary numbers by hand;
- fix order;
- weakest sources;
- `cited_by` and `supports`;
- missing, unreadable and weak sources;
- agreement reaching credibility;
- cache hits on a repeat and the claim cap;
- no claims gives `None`, not 0.

Writing these tests exposed a real claim-extraction bug (see "M6 change" in `claims/base.py.md`).
