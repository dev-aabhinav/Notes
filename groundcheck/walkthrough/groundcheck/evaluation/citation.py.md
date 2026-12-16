# `groundcheck/evaluation/citation.py`: scoring the footnote check

## What this file is for
**Analogy.** The editor-in-chief takes old footnotes whose verdict human reviewers already recorded, and checks how often our fact-checker agreed: "backs it" vs "does not back it".

**Technical.** Binary metrics over predictions: gold = human "attributable", pred = verifier said `supported`. Contradicted and not-enough-info both count as "does not support".

## Metrics
| Metric | Question it answers |
|---|---|
| Support precision / recall / F1 | When we accept a citation, are we right? Do we accept the ones humans accept? |
| Flag precision / recall / F1 | Same for rejections: the citations the product would mark "does not back this" |
| Macro-F1 | Mean of the two F1s: the headline (ADR 0022) |
| Accuracy | Simple share correct; fine here because AttributionBench is balanced 50/50 |
| Estimated vs human citation precision | Share of citations we call supporting vs share humans did. The gap is our bias on the answer-level citation precision the product reports |

`citation_metrics(predictions)` wraps `binary_scores` in the **group bootstrap** (claims about the same question resampled together), and adds latency, cost and a breakdown per source dataset.

## Why the estimated vs human pair matters
On dev, nli-xsmall estimated 0.403 while humans said 0.500: it under-accepts citations, so a product number of "40% of citations hold up" would be pessimistic. Saying this out loud is better than hiding it.

## Tests
`binary_scores` checked by hand on a tiny array; contradicted collapses to "does not support".
