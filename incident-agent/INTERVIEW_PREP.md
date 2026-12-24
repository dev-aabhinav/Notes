# Interview prep

Grows with each milestone. **Only claim what is built.** After M2 that means: a Keycloak login system with synthetic traffic, metrics, logs and six tested alerts, plus twelve scripted faults with known true causes. No agent exists yet.

## The why
On-call engineers spend the first minutes of every incident collecting the same evidence and searching old runbooks. I wanted to see whether an agent can do that reliably, and how to stop it from inventing causes.

## 30 seconds
"I'm building an agent for the first minutes of an incident. An alert fires, and it collects metrics, logs and recent changes, looks up runbooks and past incidents, and writes a short diagnosis. The part I care about most is that every claim is checked against the evidence, and if the evidence is weak it should say 'unknown'. I break a login system on purpose, so I know the true cause and can measure how often it is right."

## 2 minutes
Add these points:
1. **The LLM is not in charge.** The steps are fixed in code. The LLM only writes the diagnosis and judges claims.
2. **It cannot do damage.** The tools only read. Fixes come from a fixed list enforced in code, and a person carries them out.
3. **The claims are checked.** Code first checks that the cited evidence exists and the numbers match. Then a separate call judges each claim against only its own evidence.
4. **It can be measured.** I inject each fault and store the true cause where the agent cannot see it. Some faults have no runbook, to see whether it admits it does not know.

## Decision stories (all true)
**The tool that had died.** My plan named Promtail for collecting logs. When I checked, it had reached end of life in March 2026 and had been removed from the Loki project. The other option in my plan, Docker's Loki driver, has a documented problem where the Docker daemon can hang if Loki is down. I inject faults on purpose, so that could really happen. I chose Alloy, the official successor. Lesson: check that a tool is still alive before designing around it.

**The test I tested wrongly.** I broke each repository rule on purpose to see whether its test would fail. The test for gaps in ADR numbers stayed green. The test was right and my break was wrong: I had deleted the last file, which leaves no gap. Deleting one from the middle made it fail. Lesson: when a test does not fail, first ask whether you really broke the thing it checks.

**The monitor that was healthy and blind (M1).** cAdvisor started, passed its health check and measured no containers. I noticed only because I looked at the data. Current Docker versions keep images in containerd, and cAdvisor needed that socket's address. I added it, and a test that fails if no container is measured. Lesson: "healthy" is a statement about the process, not about its work.

**The answer in the logs (M1).** While planning which logs to collect, I realised that the fault proxy logs every fault it adds. An agent reading that would score very well and prove nothing. I collect logs only from the two services a real operator would have, renamed the proxy inside the network, and test that the tool names never appear. Lesson: evaluation data leaks in unexpected places.

**One warning per login (M1).** Keycloak wrote a warning at every login because of an old default setting: 94 of them in the first minute, against a handful of other lines. The agent will read a limited number of lines, so noise is not harmless, it pushes out evidence. I turned the setting off and did not filter the logs. Lesson: fix the source of the noise.

**The 503 that was not an error (M1).** Keycloak's own health check answers 503 while it starts and is counted with normal requests. My error-rate alert would have called every restart an outage for users. I limited it to login addresses, and a rule test keeps it that way.

**The outage without errors (M2).** I cut the network between Keycloak and its database. Nobody could log in, and my error alert stayed silent. Keycloak never answered, so there were no 5xx responses to count. Users gave up, and Keycloak recorded that as status `RESET`. I now count those as errors. Lesson: "no errors" and "no answers" look the same if you only count errors.

**The evidence that disappeared (M2).** In the same fault, the metrics vanished after about half a minute. All 50 worker threads were waiting for the database, and the metrics page needs a thread too. I raised the number, so the evidence lasts long enough for the alerts. Lesson: monitoring that shares resources with the service fails together with it.

**The undo that did nothing (M2).** I limited Keycloak's CPU and removed the limit with `--cpus 0`. Docker accepted it and kept the limit. I noticed because I checked the setting afterwards. Otherwise every later test would have run on a slow Keycloak. Lesson: verify the clean-up as carefully as the change.

**Two faults that looked the same (M2).** My "slow database" used a delay of 400 ms, and that also filled the connection pool, exactly like my "pool exhausted" fault. With 120 ms it is only slow. Lesson: test cases must be different in the way you think they are.

**The failed check I kept (M2).** In the first full run, 11 of 12 faults set off the alerts I had predicted. When the network was cut, the pool alert stayed silent. The recorded metrics showed why: the pool had 16 connections, the alert needs 18, and a pool cannot grow without a network. My prediction was wrong. I corrected it and kept the failed run in the repo. Lesson: find the reason before changing the expectation.

**The test that passed by luck (M2).** One fault passed, but with a recovery time of 0.0 seconds. Its latency was right at the alert limit, so the alert went on and off, and my check happened to look at the right moment. I made the fault stronger, and it has to be measured again. Lesson: read the numbers next to a "pass".

**The undo that needed the broken thing (M2).** My reset command logs in to Keycloak to undo admin changes. With Keycloak throttled, the login timed out, the command crashed, and the CPU limit stayed. It now undoes system faults first and carries on after an error. Lesson: recovery tools must not depend on what they repair.

## Say plainly if asked
- The traffic, users and incidents are synthetic.

## Resume bullets
None yet. They will be built only from measured results (M8).
