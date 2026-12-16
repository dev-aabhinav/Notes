# `groundcheck/credibility/__init__.py`: the archive desk's front counter

Re-exports what the rest of the code needs: `score_source`, `agreement`, `classify`, `SiteType`, `CredibilityScore`, `Level`, `Reason`, `DISCLAIMER`. Callers import from `groundcheck.credibility` and do not need to know the three modules behind it:

| Module | Desk job |
|---|---|
| `domains.py` | Archive notes from the address alone: what kind of publisher is this? |
| `signals.py` | Skimming the cutting: satire disclaimer, byline, date |
| `scorer.py` | The archive card: points, reasons, disclaimer |
