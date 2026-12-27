# M8 summary: how good is the doctor?

Date: 2026-12-27

You chose to stay with the mock. So the exam is built and tested, everything around the doctor is measured, and the doctor's own grade is **not measured yet**.

## What was built
- **Recording** (`eval/record.py`): causes every fault, saves the incident and the time of each step.
- **The exam** (`eval/diagnosis.py`): diagnoses of saved incidents, with and without the search and the claim check. A person grades blind.
- **The stopwatch** (`eval/stopwatch.py`): you against a hidden fault.
- **The evaluation page** in the web UI.

## Results
| What | Result |
|---|---|
| Alert to message, without a language model | median 1.5 s, p95 9.7 s, 24 runs |
| Simple rival: believe the best search result | 7 of 20 right, 12 of 20 among the first three |
| Faults without a runbook | the rival is wrong 4 of 4 times, because it never says "unknown" |
| Re-ranking, 30 unseen incidents | 18 with, 22 without |
| Accuracy, cost, person against agent | not measured yet |

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| Record once, diagnose often (ADR 0031) | A new model is tested in minutes, on equal evidence | Recordings become old when the tools change |
| A person grades, blind | No hidden mistakes of a judging LLM | Your time |
| The mock is never graded | No number that sounds better than it is | An empty field on the page |
| Faults only 2.5 minutes apart in this run | 70 minutes and not eight hours | Traces of the fault before. Fine for times, unfair for diagnoses |

## What we learned
- **One question causes the slow cases.** When Keycloak hangs, asking it for admin events takes the full 8 seconds.
- **Re-ranking makes the search worse here.** Ten incidents could not show it, thirty do.
- **A clean exam needs distance.** The first incident still showed the restart of the whole system.

## How to run and test
```bash
python -m eval.stopwatch
```

This one is for you. Do it several times, then update the page:

```bash
python -m eval.dashboard && docker compose up -d --build app
```

Checked on 2026-12-27: 180 unit tests, 47 database tests, 10 live tests, 9 tests of the UI. Of eight deliberate breaks in the evaluation, seven were caught at once. The eighth showed a weak test, which is repaired.

## 10 interview questions

**1. How accurate is your agent?**
I do not know yet. No language model is connected. The test for it is ready.

**2. Then what did you measure?**
The time of every step, the quality of the search and of the claim check, and what a simple method without AI reaches.

**3. Why is the median 1.5 seconds and the p95 9.7?**
Most sources answer quickly. If Keycloak hangs, one question waits for its limit of 8 seconds. So there are two groups of incidents, and an average would describe neither.

**4. How would you make the slow cases faster?**
A shorter limit for that question. But sometimes Keycloak is only slow, and the admin events are the decisive evidence. I would first look at how long it takes when it does answer.

**5. Why record incidents instead of testing live?**
Every variant sees the same evidence, and a run takes minutes and not hours.

**6. Why count "unknown" apart?**
Because it is not a mistake like a wrong cause. One number would reward guessing.

**7. Why a baseline?**
Without it, no result can be judged. Mine is the best search result: 7 of 20.

**8. What does an ablation tell you?**
What a part is worth. It showed that re-ranking harms my search.

**9. Why compare the same answer with and without the claim check?**
A language model can answer differently each time. With two answers, I would compare luck.

**10. How big is the uncertainty?**
Large. With 30 incidents, one more or less is 3 points, and I wrote faults, runbooks and questions myself.

## Teach-back questions for you
1. A friend says: "The mock mentions the right runbook in 7 of 20 cases, so your AI is 35% accurate." What do you answer?
2. Why is a gap of one minute fine for measuring time and bad for judging a diagnosis?
3. Look at the evaluation page. Which number would worry you most before using this at work, and why?
4. You know the twelve faults. How does that change the result of the stopwatch, and how would you say it in an interview?
5. Model A is right in 60% and says "unknown" in 40%. Model B is right in 70% and wrong in 30%. Which one do you want at 3 a.m.?
