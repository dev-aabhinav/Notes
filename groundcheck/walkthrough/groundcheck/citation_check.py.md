# `groundcheck/citation_check.py`: is each footnote pointing at the right archive page?

## What this file is for
**Analogy.** The reporter's draft has footnotes: "[2]" after a sentence means "archive page 2 backs this". The fact-checker reads each footnoted page **on its own** and asks: does *this* page back *this* sentence? A sentence can be true but footnoted to the wrong page, footnoted to a page that says nothing about it, or not footnoted at all even though some page backs it. Each needs a different fix, so each gets its own status.

**Technical.** For every claim, the verifier (NLI by default) is called once per source, with only that source's text as evidence. The pattern of results gives one of five statuses, and the counts give answer-level citation precision and recall.

```mermaid
flowchart TD
    C["claim + its cited ids"] --> V["verify claim against<br/>each source separately"]
    V --> Q1{cited anything?}
    Q1 -- yes --> Q2{a cited source supports?}
    Q2 -- yes --> S1[correct]
    Q2 -- no --> Q3{another source supports?}
    Q3 -- yes --> S2[wrong_source]
    Q3 -- no --> S3[unsupported]
    Q1 -- no --> Q4{any source supports?}
    Q4 -- yes --> S4[uncited_supported]
    Q4 -- no --> S5[uncited_unsupported]
```

## The pieces
- `CitationStatus`: the five statuses above. `StrEnum`, so each is a plain string in JSON.
- `SourceVerdict(source_id, cited, result)`: one claim against one source. `result` is `None` when the claim cites an id with no matching source ("[9]" when there are 3 sources): that citation points nowhere, so it can never support. `supports` / `contradicts` read the label.
- `ClaimCitations`: one claim's status and all its verdicts (cited first). Helpers list the supporting sources and the **cited sources that contradict** the claim (worse than silent; the UI will show it separately).
- `CitationReport`: all claims plus four counts; `citation_precision` and `citation_recall` are properties.

## The two metrics (definitions from the brief)
- **Citation precision** = citations whose source supports the claim ÷ all citations. "Of the footnotes, how many are right?"
- **Citation recall** = supported claims with at least one supporting citation ÷ claims that some source supports. "Of the sentences the archive backs, how many did the reporter footnote correctly?"
- Both return `None` when the denominator is 0 (an answer with no citations has *undefined* precision, not 0 and not 1). Interview point: never invent a value for 0/0.

## Why one source at a time
If we gave the verifier all sources together, it could say "supported" because of source 3 while the sentence cites source 1. Reading each alone is the only way to tell "correct" from "wrong_source". Cost: claims × sources verifier calls; fine for the handful of sources an answer has; M6 caps sources per request.

## Design notes
- Duplicated cited ids are de-duplicated in order (`dict.fromkeys`), so "[1][1]" is one citation.
- Contradiction is folded into "does not support" for the statuses, but kept visible via `contradicting_cited_ids`.
- Statuses are pure logic over verifier results, so the tests use a fake keyword verifier and need no model.

## How it was measured
AttributionBench (see `evaluation/datasets/attribution_bench.py.md`): each row is one claim with the text it cites and a human "attributable / not" label, which tests exactly the "does *this* cited source support it" step. Numbers are in the M5 summary.

## Tests (`tests/test_citation_check.py`)
Every status, including a citation to a missing id; each source is read alone; a contradicting citation is listed; precision and recall worked by hand (both 1/3); precision is `None` with no citations.
