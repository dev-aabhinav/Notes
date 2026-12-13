# `groundcheck/evaluation/extraction.py`: scoring claim extraction

## What this file is for
**Analogy.** The editor-in-chief lays a junior's underlines over her own gold underlines and asks four questions:
1. Did you underline everything I did? (**recall**)
2. Is everything you underlined something I also cared about? (**precision**)
3. Does each of your underlines hold one fact or several? (**atomicity**)
4. Did you pick the right sentences at all? (**check-worthiness**)

**Technical.** Predicted claims are *rewritten text*, so exact string matching is useless. A **covers** rule decides whether a predicted claim states a gold claim. Counts are summed over answers, and a bootstrap over answers gives 95% intervals.

## The covers rule (ADR 0023)
A predicted claim *p* covers a gold claim *g* if all three hold:
1. **Same sentence:** their spans overlap.
2. **≥ 75% of g's content words are in p**, after light stemming.
3. **≥ 50% of g's *distinctive* words are in p.** Distinctive words are words of g that no other gold claim of the same sentence uses.

### Worked example
Sentence: "The Blue Cafe opened in 1990 in Paris." Gold claims:
- g1 = "The Blue Cafe opened in 1990." Words {blue, cafe, open, 1990}; distinctive {1990}.
- g2 = "The Blue Cafe opened in Paris." Words {blue, cafe, open, paris}; distinctive {paris}.

| Prediction | covers g1? | covers g2? | Why |
|---|---|---|---|
| "The Blue Cafe opened in 1990." | ✅ | ❌ | g2: 3/4 = 75% of words, but 0/1 distinctive ("paris" missing) |
| whole sentence | ✅ | ✅ | all words present → one prediction covers 2 gold claims (atomicity 2) |
| "It opened in 1990." (pronoun) | ❌ | ❌ | g1: 2/4 = 50% < 75% ("blue", "cafe" missing) |

**Why rule 3 exists (honest history):**
- The first draft had only rule 2, at 60%. A unit test showed that "opened in 1990" then *covered* "opened in Paris", because the shared subject words alone reach 75%. It also showed that "It serves vegan pizza" covered "The Blue Cafe serves vegan pizza" (3/5 = 60%).
- With that rule, atomicity and pronoun resolution could not be measured at all.
- The draft had already been run once on **dev** before the fix. The test split was only run after the rule was fixed. This is all written in ADR 0023, because hiding it would be dishonest.

## Block by block
- `MATCH_THRESHOLD = 0.75` and `DISTINCT_THRESHOLD = 0.5`: module constants that are recorded in `run.json` (`match_threshold`).
- `_stem(word)` strips one of `ing`, `ed`, `es`, `s` if at least 3 letters remain. So "sanded" → "sand" and "tacos" → "taco". It is crude ("does" → "doe") but symmetric: both sides are stemmed the same way, so it only has to be *consistent*, not linguistically right.
- `stemmed_content_words(text)` = stems of `content_words(text)`.
- `_overlaps(a, b)` is the half-open interval overlap test: `a.start < b.end and b.start < a.end`.
- `covers(predicted, gold_text, gold_span, siblings)` applies the 3 rules. `set().union(*(...))` unions the siblings' word sets (`*` unpacks the generator into arguments). A gold claim with no distinctive words (all its words are shared) passes rule 3 automatically.
- `class AnswerScore` holds counts for one answer:
  - `matrix[p][g]` is a boolean coverage matrix;
  - `gold_covered` = gold columns with any True;
  - `pred_matched` = rows with any True;
  - `gold_per_matched_pred` = the total of True cells in matched rows (divided by `pred_matched` later, this gives atomicity);
  - check-worthiness: gold = the sentence has gold claims; predicted = some prediction's span overlaps the sentence.
- `_metrics(scores, idx)` sums counts over the answers at `idx` and divides. This is **micro-averaging**: long answers weigh more, as they do in real use. `_ratio` returns 0 for 0/0 instead of crashing (no predictions → precision 0).
- `score_extraction(gold, predictions)` calls `bootstrap(...)` from M1 with **answers as groups**: claims of one answer share a writer, topic and LLM call, so they are not independent.

## The ceiling (oracle) check
If the gold claims themselves are fed in as predictions:
- recall and precision are 1.0;
- atomicity is **1.014, not 1.0**, because 4 gold claims also cover a sibling. For example, "Some customers have expressed concerns about the prices of bone-in wings at …" contains every word of its sibling "…concerns about the prices at …". Another case: "The food at Taqueria Altamirano is exceptional" has no distinctive words at all, since "food" and "exceptional" also appear in sibling claims, so rule 3 cannot protect it.

`test_gold_claims_as_predictions_score_as_an_oracle` checks this. It is the metric's floor for atomicity.

## Measured: rule-based, test
| Metric | Value [95% CI] |
|---|---|
| Claim recall | 0.689 [0.557, 0.796] |
| Claim precision | 0.667 [0.569, 0.767] |
| Gold claims per matched prediction | 2.259 [1.965, 2.619] |

Dev differs a lot (recall 0.466 [0.312, 0.735]): one dev data-to-text answer full of "It …" sentences loses 18 of its 21 gold claims. With only 6 answers, one answer moves everything. That is why the intervals are wide and why they must be reported.

## Tests (`tests/test_extraction_eval.py`)
- Stemming.
- Same-sentence, distinctive-word and pronoun cases of `covers`.
- Perfect atomic predictions vs whole sentences on a toy answer.
- Intervals and counts; no predictions → 0, not a crash.
- The gold file's spans equal `sentence_units` output.
- 6 answers per task, 2 dev / 4 test.
- The oracle ceiling.

## Interview angle
"Your metric is word overlap. Isn't that too crude?" It is crude, but deterministic, free and explainable. The extractor is told to keep the answer's wording, so overlap is fair to it. A semantic matcher (embeddings or an LLM) would add a model to the measuring stick. If a later analysis shows overlap rejecting valid paraphrases, I would add an embedding check as a second opinion and report both.
