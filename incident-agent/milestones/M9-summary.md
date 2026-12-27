# M9 summary: finished, and what is still open

Date: 2026-12-27

## What was done
- **A demo GIF** in the README. It shows one real run: the fault, the message, the incident page, the evidence.
- **The README** has a results table, the diagram and all limits.
- **Your interview file** is complete: 30 seconds, 2 and 10 minutes, a demo script, 50 questions, resume bullets.
- **The authorship check** over the whole history. `incident-agent`: every commit is yours. Notes: every commit of this project is yours, but the very first commit of the repo (1 October, huddle project) has another author. Removing it means rewriting the whole history of Notes, which is your decision.

## Headline numbers
| Number | Say with it |
|---|---|
| 1.5 s median, 9.7 s p95 from alert to message | "without a language model" |
| 24 of 24 injected faults investigated | "synthetic, one at a time" |
| Search: 18 of 30 | "in the first three, unseen incidents" |
| Claim check: 1 of 15 false claims got through | "and it removed 9 of 15 true ones" |
| Accuracy of the diagnosis | "not measured yet" |

## Open, and only you can do it
1. **Practise with the stopwatch**, so that there is a comparison with a person.
2. **Read the 60 claim labels** in `eval/claim_labels.py`. Until then, do not say that you labelled them.
3. **Decide on a language model.** It costs money. Without it, the most interesting number stays empty.
4. **Decide on re-ranking.** The numbers say: remove it.
5. **Telegram**, if you want to show it: `docs/RUNBOOK.md`.
6. **Make `incident-agent` public**, when you can explain it.
7. **The teach-back questions** of all milestones.

## How to prepare in one week
| Day | Do |
|---|---|
| 1 | Start the system, follow the demo script twice |
| 2 | `agent/graph.py` and its walkthrough |
| 3 | `verify/claims.py`, `rag/search.py` and their walkthroughs |
| 4 | `docs/SAFETY.md`, and break something yourself |
| 5 | `docs/EVALUATION.md`, stopwatch three times |
| 6 | The 50 questions aloud |
| 7 | Explain it to a friend for ten minutes, without notes |

## 10 interview questions

**1. What are you most proud of?**
That the project can say what it does not know, in the diagnosis and in its own results.

**2. What is the weakest part?**
The diagnosis itself is not measured. After that, the claim check, which removes too many true claims.

**3. What would you do next?**
Connect a cheap model with a spending limit, record clean incidents, and grade the causes.

**4. What did you remove or not build?**
No automatic repair, no login, no router in the UI, no vector index. Each has a written reason.

**5. How did you decide on the technology?**
Each decision has a page with the alternatives and why I rejected them. There are 31.

**6. How do you know that your tests are good?**
I break the code on purpose and see whether a test fails. Several times none did, and the test was the problem.

**7. How would you explain it to a manager?**
It does the first routine minutes of an incident, shows its sources, and leaves the decision to people.

**8. What did the project cost?**
No money. All tools are free, and the models run locally. That is also why there is no real language model yet.

**9. Did you use AI to build it?**
Answer this honestly, in your own words, and then show that you can explain any file they choose.

**10. What did you learn?**
Pick one story from `INTERVIEW_PREP.md` that you can tell with details.

## Teach-back questions for you
1. Explain the whole system in two minutes, without the word "AI".
2. Someone opens a random file. How do you explain it if you have forgotten the details?
3. Which of your numbers would you defend, and which would you call weak?
4. Name three things that a company would have to change before using this.
5. Which decision would you make differently today?
