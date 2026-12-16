# `groundcheck/credibility/domains.py`: what kind of site is this URL?

## What this file is for
**Analogy.** The archivist's notes on the corkboard: "government records office", "university library", "a known satire paper", "someone's blog". They describe the **kind** of source, never whether a cutting is true.

**Technical.** `classify(url)` returns `SiteClass(site_type, rule, host)`: one of nine `SiteType`s and, in words, the exact rule that fired. Rules are suffix matches and short curated lists, tried in a fixed order.

```mermaid
flowchart TD
    U[URL] --> H["host_of: lower-case,<br/>drop www. and port"]
    H --> R1{on satire list?}
    R1 -- yes --> SAT[satire]
    R1 -- no --> R2{"gov suffix / state.xx.us /<br/>intergovernmental?"}
    R2 -- yes --> OFF[official]
    R2 -- no --> R3{encyclopedia list?}
    R3 -- yes --> ENC[encyclopedia]
    R3 -- no --> R4{social / upload list?}
    R4 -- yes --> SOC[social_media]
    R4 -- no --> R5{"academic list<br/>or .edu / ac.xx?"}
    R5 -- yes --> ACA[academic]
    R5 -- no --> R6{news list?}
    R6 -- yes --> NEWS[news]
    R6 -- no --> R7{forum list?}
    R7 -- yes --> FOR[forum]
    R7 -- no --> R8{"blog platform, /blog/,<br/>blog. host, /YYYY/MM/?"}
    R8 -- yes --> BLOG[blog]
    R8 -- no --> OTH[other]
```

## Key functions
- `host_of(url)`: accepts URLs without a scheme ("example.org/page"), returns "" for malformed ones instead of crashing (urlsplit raises `ValueError` on "http://[::1").
- `matches_domain(host, domain)`: **label-aligned** suffix match: "news.bbc.co.uk" matches "bbc.co.uk" but "notbbc.co.uk" does not. A plain `endswith` would be a bug; interview favourite.
- `site_of(host)`: registrable domain ("news.bbc.co.uk" → "bbc.co.uk") using a short list of two-label suffixes. Used by the agreement signal so two pages on one site count once. A full Public Suffix List would be more exact; documented trade-off (no new dependency).
- `satire_domains()`: reads the vendored list once (`lru_cache`) via `importlib.resources`, so it works from an installed wheel, not just the repo.

## Why this order
- Satire first: a satire site can sit on any domain.
- Government before academic: `nih.gov` is a government agency first.
- Social/upload list before the `.edu` suffix: `academia.edu` hosts anyone's uploads.
- Curated lists before URL conventions: `cnbc.com/2022/11/29/...` stays news, not "date-archive blog".

## The vendored satire list (`data/`)
`satire_domains.txt`: 108 domains whose **primary** OpenSources type is satire (commit `77dad6d`, file SHA-256 recorded in the header). LGPL-3.0, so `LICENSE-OpenSources.txt` and `NOTICE.md` sit next to it; it stays LGPL inside the MIT project and can be swapped out. 17 domains with satire only as a secondary tag were left out because their main tags ("fake", "conspiracy") mean something else. 2017 snapshot.

## Honest limits
Low coverage (on test, a type was named for 23% of URLs, all 14 correct). Lists favour big English-language institutions. Public bodies on ordinary domains and unlisted news sites fall to "other". The date-archive rule can call an unlisted news site a blog.

## Tests
24 parametrised URLs covering every rule and every ordering decision, the label-aligned match, the satire list's size and cleanliness, `site_of`.
