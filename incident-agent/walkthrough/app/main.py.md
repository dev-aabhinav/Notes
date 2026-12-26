# `app/main.py`

The front door.

## FastAPI in one minute
- **`@app.get("/incidents")`** connects an address with a function.
- The type hints do the work: `incident_id: int` turns "7" into 7 and answers 422 for "abc". `-> IncidentDetail` checks the answer.
- **`Depends(...)`**: "before this function, call that one and give me the result". `WithService` is a short name for it.

## `lifespan`
Code before `yield` runs at the start, code after it at the end. It opens the connections, creates the tables, loads the two search models, brings new runbooks into the index (since M4), and **picks up incidents whose investigation was interrupted**.

`async with (...)` closes everything at the end, also after an error.

## `Service.in_background`
- **`asyncio.create_task(work)`**: starts the work and returns immediately.
- **`self._tasks.add(task)`**: looks useless and is not. asyncio keeps only a weak reference, so Python may delete a running task. *Without this line,* an investigation could vanish now and then, which is very hard to find.
- **`add_done_callback(discard)`**: removes it when it is finished. Otherwise the set would grow forever.

## What people can change (M7)
`decide`, `resolve` and `edit_runbook`. In `resolve`, closing the incident and saving the note are in one transaction: both or neither.

## `TrustedHostMiddleware` (M7)
There is no login, so nobody from outside may get in. The port is open on your computer only. But your *browser* is on your computer too. A bad website can give its own name the address 127.0.0.1 and then talk to our service through your browser (**DNS rebinding**). The request still carries the bad name, so we refuse names we do not know.

## `app.mount("/", ...)` at the end (M7)
Serves the finished web pages. It must be last: it answers *every* address, so anything after it would never be reached.

## `make_llm(...)` at the start (M5)
An unknown provider stops the service before it opens anything.

## `load_models` (M4)
A function with one line. It exists so that a test can replace it and does not need the real models. This is the simplest form of **dependency injection**.

## `check_secret`
- Alertmanager sends `Authorization: Bearer <secret>`.
- **`hmac.compare_digest`** compares in constant time. `==` stops at the first wrong character, so an attacker could measure how much was right. Hard to exploit over a network, and free to avoid.

## `receive_alerts`
**First save, then investigate, then answer 202.** 202 means "accepted, not finished". If saving fails, Alertmanager gets an error and tries again, so no alert is lost. *If we answered before saving,* a crash would lose it.

```mermaid
sequenceDiagram
    participant AM as Alertmanager
    participant W as Webhook
    participant DB as Agent database
    participant T as Background task
    participant S as Prometheus, Loki, Keycloak
    AM->>W: alerts and secret
    W->>W: check the secret
    W->>DB: lock, join or open, save
    W->>T: start (new incidents only)
    W-->>AM: 202
    par twenty checks at once
        T->>S: read-only queries
        S-->>T: answers, or silence
    end
    T->>DB: evidence and timeline, all or nothing
```

## `/health`
Asks the database for `SELECT 1`. A health check that only says "I am running" would report a service without a database as healthy. That is the lesson from cAdvisor in M1.
