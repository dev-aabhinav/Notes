# `groundcheck/evaluation/credibility.py`: scoring the archive notes

## What this file is for
**Analogy.** The editor-in-chief compares the archivist's notes with a person's labels on a sample of real cuttings.

**Technical.** `credibility_metrics(gold, pred)` over site-type labels, with item-level bootstrap intervals:
| Metric | Meaning |
|---|---|
| accuracy | share of URLs with the right type |
| macro-F1 | mean F1 over the gold types (rare types count as much as "other") |
| coverage | share where the rules named a type other than "other" |
| precision when asserting | when a type is named, how often the label agrees |
| level accuracy | high/medium/low from site type alone vs from the gold type |

Plus per-class counts/precision/recall and a confusion list ("news -> other: 4").

## Why coverage and precision-when-asserting
"Other" costs a source nothing, but a wrong confident type ("forum" for a ministry) changes the score by up to 45 points. So the important failure is a wrong assertion, and the important weakness is silence. Plain accuracy hides both because "other" is the majority class.

`type_level(site_type)` gives the level from the site type alone (URL only), using the scorer's own constants.

## Tests
A four-item example worked by hand (accuracy, coverage, precision, macro-F1 = 5/12, confusions, per-class, level accuracy).
