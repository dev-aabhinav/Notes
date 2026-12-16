# `web/src/lib/segments.ts`: cutting the answer into highlightable pieces

## What it is for
**Analogy.** Laying the reporter's draft on the desk and cutting it into strips: one strip per underlined sentence, plain strips in between, and a mark on any strip a human reviewer had flagged.

**Technical.** `segment(text, claims, human)` returns `[{text, start, claim, human}]` in order. React then renders each piece as a highlighted span or plain text. It is a pure function (no React), so the tricky cases can be unit-tested.

## How it works
1. `owner[i]`: which claim owns character *i*. Claims are filled in order and a character already owned is skipped, so on overlap the **earlier claim wins** and no text is shown twice.
2. `marked[i]`: whether a human span covers character *i*.
3. Walk the text once and start a new piece whenever `(owner, marked)` changes. Boundaries therefore come from *both* claims and human spans: a human span can start in the middle of a claim.

`clamp` keeps spans inside the text; a bad span cannot crash the page.

**Complexity.** O(length of the answer) memory and time. Answers are at most 5,000 characters, so a per-character array is simple and fast enough. An interval-sweep algorithm would save memory, but there is no need here.

## Why spans and not search-and-replace
The API returns character offsets into the original answer (`ClaimReport.span`). Searching for the claim text would break when the same sentence appears twice or the text was normalised. Offsets are exact.

## Tests (`segments.test.ts`)
No characters lost (joined pieces equal the input); overlap; clamping; a human span inside a claim; empty text.
