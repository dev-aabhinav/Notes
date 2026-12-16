# `groundcheck/report.py`: the shape of the answer report

## What this file is for
**Analogy.** The memo template the editor-in-chief fills in for every draft. The template is fixed, so the reporter always knows where to look.

**Technical.** Frozen Pydantic models (`frozen=True, extra="forbid"`) that the pipeline fills in. The API returns them as JSON, and Postgres stores them as JSONB. There is no separate database schema to keep in step, because the model *is* the schema (ADR 0030).

```mermaid
classDiagram
    CheckReport *-- Summary
    CheckReport *-- "many" ClaimReport
    CheckReport *-- "many" SourceReport
    CheckReport *-- "0..3" WeakSource
    CheckReport *-- "many" Fix
    CheckReport *-- Meta
    SourceReport *-- CredibilityReport
    CredibilityReport *-- "many" ReasonLine
```

## Models
| Model | Holds | Why it exists |
|---|---|---|
| `ClaimReport` | text, span in the answer, label, confidence, cited / supporting / contradicting ids, citation status, evidence source, quote, rationale | The UI highlights the `span` in the answer and shows the quote. `rationale` is filled only when the LLM judge decided. |
| `SourceReport` | id, url, title, `fetch_error`, credibility, `cited_by`, `supports` | One card per source, including unreadable ones |
| `CredibilityReport` / `ReasonLine` | score, level, site type, reasons with points | A flattened copy of M5's `CredibilityScore`, so the report has no dependency on the scorer's internal classes |
| `WeakSource` | source id, reasons | "Look at these first" |
| `FixKind` / `Fix` | kind, message, claim id, source id | Ids let the UI link a fix to its claim and its source |
| `Summary` | counts, `groundedness`, citation precision / recall | The headline numbers; `None` means undefined |
| `Meta` | version, extractor, verifier + version, cost, seconds, cache hits / misses, notes | Reproducibility and honesty: what produced this report, and what went wrong |
| `CheckReport` | all of the above + `disclaimers` | The response |

## Design notes
- **`StrEnum`** for `FixKind`: each member is also a string, so it serialises to `"wrong_source"` in JSON with no custom code.
- **Tuples, not lists**: frozen models should hold immutable containers, so nobody can append to a report after it is built.
- **Disclaimer texts are constants here**, next to the model that carries them. `GROUNDING_DISCLAIMER` says the tool does not decide truth. `CITATION_PRECISION_NOTE` says the citation numbers are estimates, and that the default verifier accepted fewer citations than human judges did (0.377 vs 0.500 on AttributionBench test, M5).
- **`span`** points at the claim's sentence inside the *original* answer text. It does not point at a cleaned-up copy, so the frontend can highlight the exact characters.

## Interview line
"The report is a typed contract: the same models are the API response, the saved JSONB, and what the frontend renders. They are frozen so nothing changes after the check."
