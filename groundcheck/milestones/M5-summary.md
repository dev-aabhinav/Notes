# M5 summary: citation check and source credibility

Date: 2026-12-16. Repo commits `0a605e1` (AttributionBench) … `4dda49f` (docs). Citation tuning recorded at `6758325`; citation runs at `27b6edd`, `a371b72`, `0bedd80` and `13a913d`; credibility dev and test runs at `65e90ff` (the commit that added the test labels). Every run's tree was clean (`dirty: false` in each run.json).

## What was built and why

Two new desks in the newsroom:
- **Footnote check** (citation check): for each underlined sentence, the fact-checker reads each footnoted archive page *on its own* and says whether that page backs the sentence. Wrong footnotes, missing footnotes and footnotes to nothing get different statuses.
- **Archive notes** (credibility): a card on every source saying what *kind* of source it is, with points and reasons, and a printed disclaimer that this is not a verdict on whether it is right.

```mermaid
flowchart LR
    C["claims + cited ids"] --> CC["citation check<br/>verify each claim vs each source alone"]
    S[sources] --> CC
    CC --> ST["status per claim<br/>citation precision / recall"]
    S --> CR["credibility<br/>site type, satire list, text cues,<br/>byline, date"]
    ST --> AG["agreement:<br/>other sites backing the same claims"]
    AG --> CR
    CR --> SC["score 0-100, level,<br/>reasons, disclaimer"]
```

| Piece | What it does |
|---|---|
| `citation_check.py` | Five statuses; answer-level citation precision and recall (`None` when undefined); contradicting citations listed |
| AttributionBench loader + `evaluation/citation.py` | Pinned public benchmark of "does the cited text support the claim"; binary metrics with group bootstrap |
| `tune_citation.py`, `run_citation_eval.py` | Dev tuning with a rule committed first; dev/test/test_ood runs |
| `credibility/domains.py` | Ordered site-type rules: suffixes, curated lists, URL conventions |
| `credibility/data/` | 108 OpenSources satire domains, LGPL, pinned commit |
| `credibility/signals.py` | Satire self-descriptions, byline, date |
| `credibility/scorer.py` | 50 + points, clamp, levels, reasons, `agreement`, `DISCLAIMER` |
| `eval/credibility/` + `run_credibility_eval.py` | 70 dev + 60 test real URLs labelled by site type; coverage and precision-when-asserting |
| Docs | `CREDIBILITY.md`, ADR 0028 (citation check), ADR 0029 (credibility), EVALUATION sections and limitations, ARCHITECTURE sections, README |

## Measured results

**Citation check, AttributionBench** (macro-F1, 95% CI; test and test_ood once):

| Verifier | dev | test | test_ood | Est. citation precision, test (human 0.500) |
|---|---|---|---|---|
| word overlap | 0.620 | 0.636 [0.608, 0.663] | **0.788** [0.763, 0.811] | 0.648 |
| nli-xsmall (default) | 0.665 | **0.668** [0.640, 0.695] | 0.752 [0.729, 0.774] | 0.377 |
| nli-base | 0.681 | 0.654 [0.624, 0.682] | 0.760 [0.738, 0.783] | 0.571 |

- Threshold tuning kept 0.05 (best = default, at the grid edge).
- NLI helps a little in distribution, not at all out of distribution.
- The default under-accepts citations (0.377 vs 0.500) but catches 80% of bad ones.
- ExpertQA is hard for all (≈0.53–0.57).

**Credibility site type, hand-labelled URLs:** test (60, once) accuracy 0.783 [0.683, 0.883], coverage 0.233, precision when a type is named 14/14, level accuracy 0.850. Dev (70, used to adjust the rules): accuracy 0.886, coverage 0.429, precision when asserting 30/30.

**Not measured yet:** whole-answer statuses and citation recall; LLM judge on citations; satire detection, text cues and agreement on real pages; labeller agreement.

## Key decisions and trade-offs
- **One source at a time** (ADR 0028): the only way to tell `correct` from `wrong_source`; costs claims × sources calls.
- **Same verifier for claims and citations**: one model to maintain; dev tuning confirmed the threshold. nli-base looked better on dev but not test; not switched after seeing test.
- **Receipt, not verdict** (ADR 0029): additive points anyone can recompute; unknown sites get 0, not a penalty.
- **Primary satire tag only**: 108 of the 125 domains that carry any satire tag.
- **Test URLs drawn after the rules were committed**, from hosts never looked at; the 70 test hosts seen while writing rules were thrown away.
- **Coverage and precision-when-asserting** as the key credibility metrics, because a wrong confident type is worse than silence.

## How to run
```bash
uv run pytest
uv run python eval/tune_citation.py
uv run python eval/run_citation_eval.py --verifier nli-xsmall --split dev
uv run python eval/run_citation_eval.py --verifier nli-xsmall --split test --confirm-test
uv run python eval/run_credibility_eval.py --split dev
uv run python -c "from groundcheck.credibility import score_source; r = score_source('https://www.cdc.gov/flu/'); print(r.score, r.level, [x.detail for x in r.reasons])"
```

## Open items for you
1. **Review the credibility labels** in `eval/credibility/{dev,test}.jsonl` against `GUIDELINES.md` (and, still pending, the extraction gold labels). Record disagreements in the README there.
2. **Approve or decline the LLM provider** (ADR 0013): the judge and cascade, and an LLM run on citations, are unmeasured until then.
3. **Repo visibility:** groundcheck is still private (meant to be public) and Notes is public (meant to be private). Only you can change this in GitHub settings.
4. **Confirm the commit email** `abhinav.tiwari.civ22@itbhu.ac.in`.

## 10 interview questions with model answers

1. **How do you know a citation is wrong rather than just the claim?**
   Verify the claim against each source separately. If a cited source supports it: correct. If none of the cited sources do but another does: wrong source. If nothing supports it: unsupported. Reading sources together would hide which one supplied the support.

2. **Define citation precision and recall as you implemented them.**
   Precision: citations whose source supports the claim ÷ all citations. Recall: claims that some source supports and that have at least one supporting citation ÷ claims that some source supports. Both are `None` when the denominator is zero, because 0/0 is undefined, not 0 or 1.

3. **Why AttributionBench?**
   It labels exactly my step (claim + the text it cites → attributable or not) on real generative-search and long-form QA answers, with human labels, Apache-2.0, and has an out-of-distribution split. It does not test multi-source answers, so whole-answer statuses are not measured yet.

4. **Your NLI model loses to word overlap out of distribution. What do you conclude?**
   That the NLI advantage is dataset-specific. I report it rather than hide it, keep the default (chosen by a rule before test), and plan error analysis. One hypothesis to check: short references that repeat the claim's words favour overlap.

5. **What does "estimated citation precision 0.377 vs human 0.500" tell you?**
   The model rejects too many good citations, so any answer-level citation precision we show is biased low. The UI must call it an estimate. It also flags 80% of bad citations, so it is cautious rather than random.

6. **The tuned threshold is at the grid edge. Why not extend the grid?**
   The rule was fixed before the run. Extending it after seeing the result is choosing settings on the data, which inflates dev scores. I recorded it as a limitation.

7. **How is your credibility score explainable?**
   Start at 50; each signal adds or removes a fixed number of points and writes a reason line ("official: suffix .gov +30", "no author found 0"). The total is clamped to 0–100. Anyone can recompute it. The disclaimer is a field of every score.

8. **Isn't scoring sites by type biased?**
   Yes, and it is documented: it rewards the kind of publisher, not the page; lists favour large English-language institutions; unlisted sites get 0. I chose 0 rather than a penalty for unknown sites so small publishers are not punished, and the score is shown as a signal about kind of source, never truth.

9. **How did you avoid marking your own exam with the labelled set?**
   Partly. URLs come from a public dataset, not chosen by me; dev was used to change rules; the rules were committed; then the test sample was drawn from hosts I had not seen (the ones I had seen were thrown away) and run once. The same person still wrote lists and labels, so it is documented as circular and needs a second labeller.

10. **Why is `matches_domain` not just `host.endswith(domain)`?**
    "notbbc.co.uk".endswith("bbc.co.uk") is True. Matching must be at a dot boundary: equal, or ends with "." + domain.

## 5 teach-back questions (answer in your own words)
1. Walk through the five citation statuses with one example sentence each.
2. Why can't the citation check reuse one "verify against all sources" call per claim?
3. Recompute by hand the score of a reddit.com page with a byline and no date, and say its level.
4. What do coverage and precision-when-asserting each tell you that accuracy hides?
5. Explain why the OpenSources list is LGPL inside an MIT project and what that means for someone who copies GroundCheck.
