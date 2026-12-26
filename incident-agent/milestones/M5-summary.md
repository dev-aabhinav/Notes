# M5 summary: the doctor's round

Date: 2026-12-26

## What was built
- **The round** (`agent/graph.py`): five steps in a fixed order, run by LangGraph: gather, retrieve, diagnose, recommend, report.
- **The form** (`agent/diagnosis.py`): the LLM must fill in up to three causes, and every claim must cite evidence. Code checks the form.
- **The list of approved medicines** (`agent/actions.py`): twelve actions. Anything else becomes "call a person".
- **A plan for every failure**: a slow model, a model that talks nonsense, a broken search. The person on call still gets the evidence.
- **A stand-in doctor**: you decided to use only the mock for now. It fills in the form correctly and says on every line that it is not a diagnosis.

**Say this first in every demo:** no language model is connected yet. The agent *works*, but nobody knows how *good* it is.

```mermaid
flowchart LR
    G["gather"] --> R["retrieve"]
    R -->|evidence| D["diagnose"]
    R -->|no evidence| C["recommend"]
    D --> C
    C --> P["report"]
    D -. fails .-> C
```

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| One LLM call, code around it (ADR 0028) | Cheap, quick, easy to test | The LLM cannot ask for more evidence |
| The action is checked by code and not by the form | A wrong action does not destroy a good diagnosis | The rule is in a second place |
| High, medium, low instead of percent | No false precision | Cannot be used for calculations |
| One second chance after a wrong form | Repairs small mistakes | Up to twice the cost |
| No checkpoints | One copy of the data | After a crash, the LLM is paid again |
| Low confidence means "call a person" | No risky advice from a guess | More calls at night |

## What we learned by testing
- **LangGraph stops silently after an error handler.** I tried the library in a small file before using it. The step failed, the fallback ran, and then nothing: no next step and no error. The handler must name the next step itself.
- **A rule that never matched.** I told LangGraph to repeat after a `TimeoutError`. Its time-out error has another name and is not related to it. So nothing was repeated, and nothing complained.
- **Both now have tests.** I removed each repair on purpose, and tests failed. Six other deliberate breaks were caught too.
- **One dead system costs time.** In a real run, collecting the evidence took 8 seconds because Keycloak hung and did not answer. This is a single run on one machine, so do not quote it.

## How to run and test
```bash
docker compose up -d --build --wait
```

```bash
python -m chaos run pool_exhausted --seconds 90
```

After about a minute, look at `diagnosis` and `timeline`. The number of your incident is in http://localhost:8000/incidents.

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

Checked on 2026-12-26: 113 unit tests, 24 database tests and 10 tests on the running system pass. The live tests expect a quiet system, so wait a few minutes after a fault. One fault was followed from the alert to the saved diagnosis.

## 10 interview questions

**1. Walk me through your agent.**
An alert opens an incident. Code asks twenty fixed questions and looks up three documents. The LLM gets both and fills in a form with up to three causes, each with claims that cite evidence. Code checks the form, chooses an action from a fixed list and saves everything. An incident always ends with a result, even if that is "unknown, call a person".

**2. Is it really an agent if the steps are fixed?**
By a strict definition, it is a workflow with an LLM inside. An agent chooses its next step itself. I decided against that because the LLM reads logs, and outsiders can write into logs. They should not be able to choose the next step. I would rather have a boring name than a surprising system.

**3. What does LangGraph give you that a simple loop does not?**
Time limits, repeats and fallbacks for each step, and a typed state. I could write it as five function calls. I also had to learn two of its traps. So it is useful, but it is not what makes the agent work.

**4. How do you get structured output from an LLM?**
I give it a JSON schema and check the answer with Pydantic. Unknown fields, missing evidence and invented IDs are refused. It gets one more try with the error message. After that, the cause is unknown.

**5. The LLM recommends "delete all users". What happens?**
Code compares it with twelve allowed actions. It is not one of them, so the recommendation becomes "call a person". The invented text is neither saved nor shown, because it could come from an attacker. And the agent carries out nothing anyway.

**6. Why not let the JSON schema enforce the list?**
The schema shows it, so the model usually follows it. But if it does not, a strict form would throw away the whole answer, including a correct cause. I check the action separately.

**7. What if the LLM provider is down?**
Two attempts of thirty seconds each. Then the diagnosis is "unknown", and the person still gets the evidence, the runbooks and a timeline that says what failed. The tool must not be worse than having no tool.

**8. Why do you not repeat after every error?**
Repeating helps with a busy server. It does not help with a bug in my code, and it can cost money twice. So only two kinds of error are repeated.

**9. How accurate is it?**
Not measured yet. So far a mock stands in for the model, so any number would be meaningless. The faults have known causes, and the evaluation is planned. I can show you what happens when each part fails, because that is tested.

**10. Does a cited ID prove that the claim is true?**
No. It only proves that the evidence exists. A model can cite E4 for something that E4 does not say. That is the next milestone: each claim is checked against the text it cites.

## Teach-back questions for you
Answer these in chat, in your own words:

1. Loki is down, and everything else works. Describe what each of the five steps does.
2. Someone removes `goto="recommend"` from `no_diagnosis`, because "the arrow is already in the drawing". What will a person on call see during the next LLM outage?
3. A colleague wants the confidence in percent, "so that we can restart automatically above 90". Give two reasons against it.
4. The form accepts `"action": "delete_all_users"` without complaint. Why is that not a security hole? Where does it stop?
5. In a demo, somebody says: "Great, it found the right cause!" and points at the mock's answer. What do you say, and why does the mock's text help you?
