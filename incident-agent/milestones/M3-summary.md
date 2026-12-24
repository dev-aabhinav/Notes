# M3 summary: the reception desk and the nurse

Date: 2026-12-24

## What was built
- **The reception desk** (`app/`): a web service that receives alerts, decides whether they belong to a known incident, and keeps the patient file.
- **The nurse** (`tools/`): twenty fixed questions to Prometheus, Loki and Keycloak, all asked at the same time. Each answer gets a number, its query and a time.
- **The patient file**: four tables for incidents, alerts, evidence and the timeline, in the agent's own database.

Inject a fault, and about a minute later an incident with evidence appears at http://localhost:8000/incidents. Nobody has diagnosed anything yet. That is M5.

```mermaid
flowchart LR
    AM["Alertmanager"] -->|secret| W["Webhook"]
    W --> G{"Known? Active incident?"}
    G -->|known| U["Update"]
    G -->|joins| J["Add to the incident"]
    G -->|new| N["Open an incident"]
    N --> Q["Twenty questions at once"]
    Q --> P["Prometheus: 14"]
    Q --> L["Loki: 5"]
    Q --> K["Keycloak: 1"]
    P --> F[("Evidence E1 to E20")]
    L --> F
    K --> F
```

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| A fixed list of questions (ADR 0026) | Predictable, fast, and logs cannot influence what is asked | A cause that no question touches stays hidden |
| A failed source becomes evidence | One dead system does not stop the investigation | The reader has to notice the gap |
| Join by system and activity (ADR 0025) | One outage is one incident | Two different problems at once are mixed up |
| Unfinished work is a row in the database | No job queue needed, survives a restart | Only one copy of the service |
| SQL by hand (ADR 0024) | Few parts, everything visible | Only tests check the SQL |
| Read-only in three places | A mistake in one does not matter | A little more setup |

## What we learned by testing
- **The right role was not enough.** The agent's account had the right to read events, and Keycloak still answered 401. This version also wants the token to be marked as meant for the admin API, with a scope called `kc-admin-api`. Unit tests could not have found that. The test on the running system did, on its first run.
- **The most important log line had no level.** "Killed" is printed by a shell script and not by Keycloak. Searching for errors would have missed it.
- **"Uncaught server error" says nothing.** The real cause is several errors deep in the same line.
- **Old incidents look new.** With only "highest: 55", the peak of an incident ten minutes ago looked like part of this one. Now the time is shown.
- **One container, three memory values.** After a container was recreated, the old and the new one were both reported.
- **I nearly broke my own measurement.** While faults were still being measured, I added a required variable to `docker-compose.yml`. The undo step uses that file and would have failed. I noticed in time. Lesson: do not change a system that is being measured.

## How to run and test
New in `.env` is `AGENT_CLIENT_SECRET`. If you made `.env` before M3, start fresh:

```bash
docker compose down -v
```

```bash
rm .env
```

```bash
python3 scripts/init_env.py
```

```bash
docker compose up -d --wait
```

Then break something and look at the incident:

```bash
python -m chaos run client_secret_rotated --seconds 120
```

```bash
curl -s http://localhost:8000/incidents/1
```

The tests:

```bash
./scripts/check.sh
```

```bash
pytest -m db
```

```bash
pytest -m stack
```

Checked on 2026-12-24: 68 unit tests, 10 database tests and 9 tests on the running system pass. Eight deliberate breaks were all caught, such as removing the lock, the secret check, the read-only guard and the timeout.

Two faults were followed from start to finish on the running system. A rotated client secret and a crashed Keycloak each opened one incident with twenty pieces of evidence. For the crash, one of the twenty was marked as not available: Keycloak could not be asked about itself. Collecting took about 0.1 seconds. That is from a few single runs on one machine, so do not quote it.

## 10 interview questions

**1. What happens between an alert and the evidence?**
Alertmanager sends the alert with a secret. The service checks it, stores the alert and opens or finds an incident, all in one transaction. It starts a background task and answers 202. The task asks twenty questions at the same time and saves all answers together.

**2. Why answer before the investigation is finished?**
Alertmanager waits only for a limited time and sends the message again if there is no answer. With an LLM, an investigation takes longer than a webhook should. So I save first, answer, and work afterwards.

**3. What if the service crashes during the investigation?**
The incident is already saved and has no `investigated_at`. At the next start, the service looks for such incidents and repeats them. The time window ends when the incident was opened, so it sees the same period.

**4. Two webhook messages arrive at the same moment. What can go wrong?**
Both look for an open incident, both find none, and both open one. A PostgreSQL advisory lock lets one finish first. I test it with eight messages at once.

**5. How do you recognise a duplicate?**
Alertmanager gives each alert a fingerprint, calculated from its labels. The fingerprint plus the start time identifies one occurrence. There is also a unique constraint in the database, in case my code is wrong.

**6. Why does the LLM not choose the queries?**
Three reasons. Text in logs comes from outsiders, and it should not decide what is asked. Every incident gets the same questions, so results can be compared. And twenty fixed queries at once are faster than an LLM asking one after another. The price is that I can only find what I ask about.

**7. How do you guarantee that the tools are read-only?**
In three places. The HTTP client refuses everything except GET and the login. The Keycloak account may only read events, and a test checks that it gets a 403 for creating a user. And the container has no access to Docker.

**8. What if Loki is down?**
Its five answers are marked as not available, and the other fifteen are still there. The timeline names what is missing. An investigation tool must work while things are broken.

**9. How do you test tools that talk to other systems?**
At three levels. Small invented answers for special cases such as NaN. Real answers, recorded during two faults and replayed. And tests on the running system, because recordings get old. The third level found a permission problem that the other two could not see.

**10. Where is your evidence biased?**
I wrote the twenty questions after I had seen the faults. Someone with a new kind of fault would not have that advantage. My accuracy will be measured on faults that my questions fit, and I say so in the evaluation.

## Teach-back questions for you
Answer these in chat, in your own words:

1. An outage starts at 10:00 and lasts two hours. At 11:30, a new alert fires. Does it join the incident or open a new one? Which part of the rule decides?
2. Someone deletes the line `self._tasks.add(task)` because "it does nothing". All tests pass. What can happen in real life, and why is it hard to find?
3. The agent's Keycloak account could simply be the administrator. It would have saved me an hour. Give two reasons why that is a bad idea, one of them about a mistake and one about an attack.
4. `FailedLoginSpike` fires. The evidence says: top user name "(none)", 51 addresses, 24 user names, one change by an administrator. What do you think happened? Which piece of evidence convinces you most?
5. Why does the time window end when the incident was opened, and not "now"? Describe a situation where "now" gives a wrong diagnosis.
