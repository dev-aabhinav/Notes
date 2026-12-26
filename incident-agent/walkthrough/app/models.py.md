# `app/models.py`

**New in M7:** `Resolution`, `Decision` and `NewText` are what the web UI may send. Each text has a maximum length. `action_description` is a **computed field**: it is not stored, but added when the answer is sent.

**Pydantic** checks data against types. FastAPI uses it twice: for what comes in, and for what goes out.

- **`Literal["firing", "resolved"]`**: any other word gives an error 422 before our code runs.
- **`startsAt`** and not `starts_at`: that is Alertmanager's spelling.
- **Fields that are not listed are ignored**, so a new Alertmanager version does not break anything.
- **`labels.get("system", "unknown")`**: an alert without a system still opens an incident. Losing an alert would be worse than a poor grouping.
- **`...Out` classes**: what the API returns. *Without them,* every column we add to a table later would be public at once.
- **`IncidentDetail(IncidentSummary)`**: has all the fields of the summary, and three more.
