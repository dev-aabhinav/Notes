# Interview prep

Grows with each milestone. **Only claim what is built.** After M1 that means: a Keycloak login system with synthetic traffic, metrics, logs and five tested alerts, all started with Docker Compose. No agent exists yet.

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

## Say plainly if asked
- The traffic, users and incidents are synthetic.

## Resume bullets
None yet. They will be built only from measured results (M8).
