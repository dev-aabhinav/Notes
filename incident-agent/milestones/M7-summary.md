# M7 summary: paging the team, and the patient file on a screen

Date: 2026-12-26

## What was built
- **The message** (`app/notify.py`): severity, most likely cause, up to three claims with evidence, the recommended action and a link. It goes to a local receiver, or to Telegram.
- **The web UI** (`web/`): the list of incidents, one incident with everything about it, and the runbooks.
- **From claim to evidence in one click.** Supported claims are green. Removed ones are crossed out, with the reason.
- **Approve or reject**: written into the timeline. Nothing is carried out.
- **Resolve**: you write the real cause, and the incident becomes a past case that the next search can find.
- **Runbook editor**: the search uses the new text at once.

```mermaid
sequenceDiagram
    participant A as Agent
    participant C as Chat
    participant P as You
    participant UI as Web UI
    participant S as Search
    A->>C: Cause, evidence, link
    C->>P: Message
    P->>UI: Open the link, click a claim, read the evidence
    P->>UI: Real cause and what helped
    UI->>S: New past case
    Note over S: The next similar incident can find it
```

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| The local receiver is the default (ADR 0012) | Anyone can try it without an account | The demo is not a real chat |
| Text without formatting, and nothing clickable | An attacker cannot place a link | The message looks plain |
| Mark "investigated" after the message | It is never lost | It can come twice after a crash |
| No login, this computer only (ADR 0030) | Works while Keycloak is broken | Not ready for a team. Nobody knows who approved |
| Only people write past cases | The agent cannot confirm its own mistakes | You must write something |
| One service for API and pages | One address, fewer rules | API and pages are released together |

## What we learned by testing
- **A real browser found what eight tests did not:** words typed right after "Save" were lost. The editor is locked for that moment now.
- **Two kinds of time on one page.** The page shows your local time, and the evidence contains UTC. It says so now.
- **A foreign website could have used your browser** to reach the service. Requests with an unknown host name are refused.
- **All nine deliberate breaks were caught**, for example a token in an error message and a forgotten field.

## How to run and test
```bash
docker compose up -d --build --wait
```

```bash
python -m chaos run pool_exhausted --seconds 90
```

Open http://localhost:8000. The message is here:

```bash
docker compose logs chat
```

The tests of the web UI need Node 24:

```bash
cd web && npm ci && npm run check
```

Checked on 2026-12-26: 170 unit tests, 47 database tests, 10 tests on the running system and 8 tests of the UI pass. One fault was followed from the alert through the message and the browser to the saved note.

**Not checked:** a message to the real Telegram. That needs your bot. The steps are in `docs/RUNBOOK.md`, "Send messages to Telegram".

## 10 interview questions

**1. What does a person on call get, and when?**
A chat message with the most likely cause, how sure the agent is, up to three claims with their evidence, the recommended action and a link. How long this takes is not measured yet. That is part of the evaluation.

**2. What happens if the chat is down?**
Three attempts, and then the timeline says that the message was not sent. The incident is complete and visible in the UI. A wrong token is not tried again, because it stays wrong.

**3. Can the message be lost or come twice?**
It can come twice. I mark the incident as finished only after sending. If the service crashes in between, it starts again and sends again. For an alarm, twice is better than never.

**4. How does the agent learn?**
Not by training. When a person closes an incident, they write the real cause. This note is stored in the search, and the next similar incident can find it. The model itself does not change.

**5. Why does it not learn from its own diagnoses?**
Because a wrong diagnosis would be found next time and look like proof. Only text from people becomes a past case.

**6. What does "Approve" do?**
It writes the decision into the timeline, nothing else. If the service could restart containers, it would need rights over the whole machine, and it reads text from strangers.

**7. Your UI has no login. Isn't that a problem?**
For a team, yes. This is a demo on one computer: the port is open only there, and foreign host names are refused. I could not use the demo's Keycloak, because the agent has to work while it is broken. A real installation needs a login in front, and a name next to each decision.

**8. How do you protect the page against text from logs?**
React shows all text as text, and I never insert HTML. A test puts an HTML element into a log line and checks that it does not appear as an element.

**9. How do you keep the types in Python and TypeScript in step?**
Both sides check the same example file. TypeScript does not build if a type does not fit, and a Python test fails if a field is missing or too many. It is simpler than generating code.

**10. Why React for such a small tool?**
Claims open their evidence, forms survive the automatic reload, and the editor shows errors. That is interactive enough. I left out a router library and a state library, because four pages do not need them.

## Teach-back questions for you
Answer these in chat, in your own words:

1. Somebody tries to log in with the user name `http://free-coffee.example`. Follow this text: evidence, LLM, web UI, chat message. What happens to it at each place?
2. A colleague suggests: "Let's save the agent's diagnosis as a past case automatically, that saves work." Explain with an example what goes wrong.
3. You edit a runbook in the UI. Then you restart the service, and later somebody changes the same file in the repo. Which text does the search use after each step, and how does the service know?
4. Why does `finish` come after `post`? What would the other order mean at 3 a.m.?
5. The page is at `/#/incidents/7`, and the API at `/incidents/7`. What does the server receive in each case?
