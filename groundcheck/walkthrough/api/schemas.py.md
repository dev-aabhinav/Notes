# `api/schemas.py`: request and response bodies

## What this file is for
**Analogy.** The form at the front counter: what you must fill in, and how long each box may be.

**Technical.** Pydantic models that FastAPI uses to validate request JSON (failures become **422** with field-level messages) and to document the API at `/docs`.

## Limits are part of the contract
| Limit | Value | Why |
|---|---|---|
| answer | 1–5,000 characters | about 15 sentences; longer answers are cut at 15 claims anyway |
| sources | 1–5 | cost is claims × sources verifications (at most 75) |
| source text | ≤ 50,000 characters | the same cap as fetched pages; bounds memory |
| title | ≤ 300 characters | display only |

## Models
- **`SourceIn`**: `url`, `text`, `title`. `extra="forbid"` rejects unknown fields, so a typo like `"txt"` fails loudly instead of being ignored. The `model_validator(mode="after")` requires a URL *or* non-empty text. `HttpUrl` validates the URL shape before our fetcher ever sees it.
- **`CheckRequest`**: `answer` and `sources`. The `json_schema_extra` example appears pre-filled on the `/docs` page. **Source *i* (from 1) is what "[i]" means.**
- **`CheckResponse`**: `id` (`None` if saving failed) and `report` (`CheckReport` from the library, reused, not copied).
- **`SavedCheck`**: id, created_at, answer, and `report` as a plain dict. A saved report from an older version may not match today's model, so it is returned as stored.
- **`Ready`**: what `/ready` reports.

## Interview line
"The limits live in the schema, so FastAPI enforces them before any model runs, and they bound the worst-case cost of one request."
