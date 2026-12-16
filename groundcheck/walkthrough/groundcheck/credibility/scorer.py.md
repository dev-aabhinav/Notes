# `groundcheck/credibility/scorer.py`: the archive card (points + reasons)

## What this file is for
**Analogy.** A card stapled to each cutting: one line per thing the archivist noticed, with points, and a total. Anyone can add it up again. Printed at the bottom: "this card describes the kind of source, not whether it is right."

**Technical.** `score_source(url, text, *, author, published, agreeing_sites, today)` → `CredibilityScore(score, level, site_type, reasons, disclaimer)`.

```mermaid
flowchart LR
    N["start at 50"] --> T["site type<br/>-40 .. +30"]
    T --> S["satire cue<br/>-30 once"]
    S --> A["author +5"]
    A --> D["date +5"]
    D --> G["agreement<br/>+5 per site, max +10"]
    G --> C["clamp 0..100<br/>high ≥70, medium ≥40, low"]
```

## Weights
| Signal | Points |
|---|---|
| official / academic / encyclopedia / news | +30 / +25 / +20 / +20 |
| other | 0 |
| blog / forum / social media / satire | −10 / −15 / −20 / −40 |
| satire cue in the text | −30 |
| named author / date | +5 each |
| agreement | +5 per other independent site, cap 2 |

Rationale: site-type points follow how much editorial process that kind of site usually has. "Other" is 0 because knowing nothing is not evidence against a site. Agreement is capped because consensus among the answer's sources is not truth (several sites can copy one press release).

## `agreement(supporting, site_by_source)`
Input: claim id → ids of sources that support it (from the citation check), and source id → registrable domain. For each source: the largest number of *other sites* supporting any one claim it supports. Same-site pages count once, so a site cannot vouch for itself.

## Design notes
- Every reason is a `Reason(signal, points, detail)`; zero-point lines ("no author found") are kept so the user sees what was checked.
- `DISCLAIMER` is a field of every score object: the API and UI cannot drop it by accident.
- `agreeing_sites=None` means "not computed" (one source) and writes no line; `0` writes "no other independent site supports the same claims".
- Metadata (`author`, `published`) wins over text detection when given (M6 can pass HTML meta tags).

## Interview line
"It is a receipt, not a verdict: start at 50, add points for the kind of site and a few visible signs, print every line."

## Tests
Arithmetic for a full card (cdc.gov with author, date and capped agreement = 100); satire site plus cue clamps to 0; unknown site is exactly 50; pasted text with metadata = 60; level boundaries 69/70 and 39/40; agreement counts sites, not pages.
