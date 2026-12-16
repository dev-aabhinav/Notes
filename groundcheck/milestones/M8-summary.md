# M8 summary: error analysis and one targeted change

Date: 2026-12-16. Repo commits, in order:
- `1cf46ff`, `42d7582`: error analysis script, hand-labelled sample, and the analysis run.
- `e9c24f6`: `skip_wordless` and the hybrid NLI mode, with tests.
- `9c04e2a`: the selection rule, committed before any scoring.
- `3d8c9fe`: `compare_runs` for label metrics.
- `c01595d`: dev selection run 1 (no winner).
- `296ca0a`: two-call hybrid.
- `6fe9ec3`: dev selection run 2 (no winner).
- `ea4bb59`: opt-in `nli-xsmall-hybrid`.
- `3a51c61`, `0d35c43`: dev and test runs, and the paired test comparison.
- `1c3388b`: dashboard row.
- `aa3e46b`: docs (ADR 0034).

## What was built and why

The editor-in-chief pulled the fact-checker's wrong calls on last month's practice drafts (RAGTruth dev) and sorted them into piles. The biggest problem is the fact-checker saying "can't tell" about sentences that really are backed: 424 of 869.

| Pile | Count | What it means |
|---|---|---|
| Diluted | 44 | One clipping backs the sentence on its own (P ≥ 0.5), but stapled to four others it does not (example: P 0.99 alone, 0.07 joined). |
| Junk clippings | 93 | At least half of the five clippings are JSON punctuation (`{`, `},`). All are Data2txt. |
| Other | 287 | 30 labelled by hand: 10 need two or more clippings, 5 are meta-statements ("Unable to answer…"), 4 are JSON fields, 4 are summaries or judgements, 3 paraphrases, 2 questionable labels, 1 list fragment, 1 retrieval miss. |

Two targeted fixes were built:
1. **`skip_wordless`:** throw out clippings without real words before choosing five.
2. **Hybrid reading:** read the stapled page and each clipping alone. "Backed" if either says so; "contradicted" only from the stapled page.

A rule was written and committed before any number was computed:
- **Candidates:** four.
- **Gates:** RAGTruth gain interval above 0; FEVER drop ≤ 0.01; flag F1 not lower; model time ≤ 3× the default.

```mermaid
flowchart TD
    A["424 missed supported claims"] --> B["44 diluted"] & C["93 junk clippings"] & D["287 other"]
    B --> H["hybrid mode"]
    C --> S["skip_wordless"]
    H & S --> R["rule (committed first)"]
    R -->|"skip: no clear gain, FEVER drops"| X["rejected"]
    R -->|"hybrid: quality gates pass, 98 ms > 90 ms"| O["opt-in variant, default unchanged"]
    O --> T["test once: RAGTruth 0.321 → 0.347"]
```

## Results (all from saved runs)

**Dev** (`eval/results/2026-12-16_tuning_evidence_dev_rerun`):

| Candidate | FEVER dev F1 | RAGTruth dev F1 | Gain [95% CI] | Model ms / claim |
|---|---|---|---|---|
| baseline | 0.744 | 0.317 | – | 30 |
| skip | 0.727 | 0.328 | +0.011 [−0.017, +0.039] | 30 |
| hybrid | 0.744 | 0.353 | +0.036 [+0.025, +0.047] | 98 |
| hybrid+skip | 0.728 | 0.364 | +0.047 [+0.017, +0.076] | 91 |

No candidate passed. The default stays `nli-xsmall`, and hybrid ships as the opt-in `nli-xsmall-hybrid`.

**Test, once** (`eval/results/2026-12-16_comparison_test_hybrid_vs_default`):

| Metric | Before (default) | After (hybrid) | Paired gain [95% CI] |
|---|---|---|---|
| RAGTruth macro-F1 | 0.321 | 0.347 | +0.026 [+0.021, +0.031] |
| RAGTruth flag precision | 0.144 | 0.162 | +0.018 [+0.012, +0.024] |
| RAGTruth flag recall | 0.798 | 0.763 | −0.035 [−0.060, −0.012] |
| RAGTruth accuracy | 0.546 | 0.614 | +0.067 [+0.057, +0.078] |
| RAGTruth ECE | 0.527 | 0.452 | – |
| FEVER macro-F1 | 0.746 | 0.746 | tied |
| Mean latency per claim | FEVER 23 / RAGTruth 184 ms | FEVER 51 / RAGTruth 285 ms | – |

**Honest reading:**
- The gain is real but small.
- Hybrid's RAGTruth interval [0.324, 0.373] still overlaps word overlap's [0.318, 0.348].
- About one RAGTruth flag in six is right.
- The largest piles (multi-passage claims, meta-statements, JSON) are untouched.

## Decisions
- **Write the rule first, keep it after.** The latency gate was the one hybrid failed. Loosening it after seeing the quality numbers would make the whole rule meaningless, so the default did not change.
- **The batching fix was allowed.** It changes speed, not predictions (dev scores moved only in the third decimal). Both runs are committed and the ADR names both.
- **Test was run for hybrid anyway.** It is the one change M8 produced and the one a reader would ask about. It was run once, after everything was fixed on dev.
- **Product unchanged.** The product and the citation check use the default verifier, so M5 and M6 numbers stay valid.

## How to run
```bash
uv run python eval/error_analysis.py                 # piles + hand-label counts
uv run python eval/error_analysis.py --print-sample  # the 30 claims to label
uv run python eval/tune_evidence.py                  # the M8 rule on dev (scores cached)
uv run python eval/run_eval.py --dataset ragtruth --split dev --verifier nli-xsmall-hybrid
uv run python eval/compare_runs.py eval/results/2026-12-16_ragtruth_test_nli-xsmall-hybrid eval/results/2026-12-15_ragtruth_test_nli-xsmall --metric macro_f1
```

## 10 interview questions and answers

1. **How did you decide what to improve?**
   I sorted every missed supported claim on dev into piles by rules that need no judgement: one passage entails alone; half the passages are punctuation; other. Then I hand-labelled a random sample of the rest. Two piles had a clear mechanical cause, so they got the two fixes.

2. **Why do you say joining passages "dilutes" evidence?**
   The NLI model was trained mostly on one-sentence premises. With five sentences joined, a sentence that matches the claim almost word for word can get P(entailment) 0.07, against 0.99 on its own. I measured that directly on dev examples.

3. **Why not just use "max" mode, which scores each passage alone?**
   In M4 max lost to concat on every model. Single passages out of context produce many false contradictions. Hybrid takes the single-passage score only for entailment and keeps contradiction from the joined premise.

4. **What does "pre-registered" mean here, and why bother?**
   The candidates, threshold grid, gates and tie-break were committed (`9c04e2a`) before any score existed. Otherwise it is too easy to pick the rule that makes your favourite win. The git history proves the order.

5. **Hybrid was better. Why isn't it the default?**
   It failed the latency gate I had set: 98 ms against 90 ms model time per claim. Changing the gate after seeing the results would be moving the goalposts. Whether 2× latency is worth +0.026 macro-F1 is a product call, now documented for whoever makes it.

6. **You changed the code between the two dev runs. Isn't that tuning?**
   The change only split one padded batch into two calls. It changes speed, not what the model decides (scores moved in the third decimal). Both runs and the reason are committed. I stopped there instead of optimising until it passed.

7. **How do you know the test gain is real?**
   A paired group bootstrap: resample whole answers, compute both systems' macro-F1 on the same resample, keep the difference. The 95% interval is [+0.021, +0.031], well above 0. Hybrid was right on 205 test claims where the default was wrong, and wrong on 5 where the default was right.

8. **What got worse?**
   RAGTruth flag recall fell from 0.798 to 0.763: hybrid calls more sentences supported, including some that are not. Latency roughly doubled. FEVER did not change.

9. **Why didn't skipping punctuation passages help?**
   It removed the junk, but the slots filled with JSON key/value lines that the model reads no better. The dev gain was +0.011 with an interval through 0, and FEVER dropped. The real fix for JSON is turning it into sentences, which I list as next.

10. **What is the biggest remaining source of error?**
    From the hand sample: claims that need two or more passages combined, then meta-statements that the labels count as "supported", JSON-only facts, and judgements. Those need better claim extraction, structured-data handling or a stronger judge, not threshold tweaks.

## 5 teach-back questions
1. Using the newsroom picture, explain what "dilution" is and how hybrid reading avoids it without bringing back the false contradictions of max mode.
2. Walk through `EvidenceSelector.select` with `skip_wordless=True` on `["{", "\"WiFi\": \"free\",", "}"]`. What positions come back, and why do positions count the dropped passages?
3. Explain each of the four gates in `eval/tune_evidence.py` and which one each candidate failed.
4. Explain how `compare_runs.py --metric macro_f1` builds its interval. Why is it narrower than comparing two runs' separate intervals?
5. Read the test before/after table aloud and say, in one honest sentence each, what improved, what got worse and what it does not show.
