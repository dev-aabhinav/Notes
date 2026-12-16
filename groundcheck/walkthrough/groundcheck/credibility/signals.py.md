# `groundcheck/credibility/signals.py`: what the page says about itself

## What this file is for
**Analogy.** The archivist skims the cutting: is there a "this is satire" footer? A byline? A date?

**Technical.** Three regex detectors that return the **matched text** (so the score can quote it as a reason):
- `satire_cues(text)`: list of satire self-descriptions found.
- `find_author(text)`: a byline in the first 2,000 characters.
- `find_date(text, today=...)`: the earliest plausible date in the first 2,000 characters.

## Design decisions
- **Only self-descriptions count as satire cues.** "this article is satire", "for entertainment purposes only", "all articles are fictional"… The bare word "satire" is excluded so a news story *about* a satire show is not penalised (there is a test for exactly that).
- **Byline pattern**: line starts with "By", "Written by", "Author:", followed by 2–4 capitalised words on the same line. Words may be initials ("Q."). The pattern is case-insensitive for "By", which also loosens the name, so the code re-checks that every name word starts with a capital: "By clicking here" is rejected. A bug found while testing: the first version required 2+ letters per word, so "Jane Q. Smith" failed; fixed by allowing an initial.
- **Dates**: ISO (`2024-03-05`), "March 5, 2024", "5 March 2024". Years after `today` are ignored (probably not a publication date). `today` is a parameter so tests are deterministic.
- **Head of page only**: bylines and dates sit under the headline; "by" deep in the body is usually prose.

## Why regex and not a model
Cheap, deterministic, explainable, and a reviewer can read the whole rule set in a minute. The cost: easy to miss (no disclaimer → no cue) and easy to fake (a false byline).

## Not measured yet
None of these are measured on real pages (the labelled set has URLs only). Only unit tests.
