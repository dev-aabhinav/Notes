# M2 summary: twelve ways to break it

Date: 2026-12-24

## What was built
- **Twelve faults** (`chaos/catalogue.py`), each with a true cause, a way to cause it and a way to undo it.
- **A command** to run one: `python -m chaos run <fault>`. It writes the true cause and the times to a file the agent must never see.
- **Two simulated attacks** (`simulator/attack.py`).
- **A sixth alert**, `LogVolumeHigh`.
- **A check run** (`eval/verify_faults.py`) that causes every fault and records which alerts fire.

In the hospital: actors who play patients. Each one knows the illness they are playing, and the answer lies in a sealed envelope. The doctor does not exist yet.

```mermaid
sequenceDiagram
    participant C as chaos
    participant S as Watched system
    participant A as Alertmanager
    participant L as Label file
    C->>S: inject the fault
    S->>A: alert fires
    Note over S,A: later, the agent works here
    C->>S: undo the fault (always)
    C->>L: true cause, start, end
```

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| Four faults share one alert | The alert name does not give the answer | A harder test for the agent |
| Undo in `finally`, plus `chaos reset` | No fault stays active unnoticed | A little more code |
| Two faults without a runbook | We can test whether the agent says "unknown" | Two faults it may never solve |
| Log flood instead of a full disk | Safe on your own computer | A real full disk is not tested |
| Admin changes through the admin API | They leave admin events, like real ones | Undoing them leaves events too |
| 200 worker threads in Keycloak | The metrics survive longer during an outage | More memory per waiting request |

## What we learned by testing
- **An outage without errors.** With the network cut, Keycloak never answered. Nothing was counted as an error until I included requests the user had given up on.
- **Monitoring can fail together with the service.** Waiting logins used all threads, so the metrics disappeared too.
- **A wrong expectation.** In the first full run, 11 of 12 faults behaved as I had predicted. `network_partition` did not set off the pool alert. The pool had 16 connections when the network was cut and could not open new ones, so it never reached 18. I corrected the prediction and kept the failed result in the repo.
- **A lucky pass.** `keycloak_cpu` passed, but the report said it recovered in 0.0 seconds. That is impossible for a real fault. The alert had been going on and off, because latency was right at the limit. I made the fault stronger.
- **The undo command needed the thing that was broken.** `chaos reset` tried to log in to Keycloak while Keycloak was still throttled, failed, and left the CPU limit in place. It now undoes system faults first and continues after an error.

## Results
First full run, catalogue version 1: 11 of 12 faults set off the predicted alerts. The times are in `docs/EVALUATION.md` in the project repo. The two corrected faults were then repeated three times each, and all six runs set off the expected alert. In the three repeated network cuts, the pool alert fired too. In the first run it had not. So it really does depend on what happened before, and removing it from the must-fire list was right.

## How to run and test
```bash
python -m chaos list
python -m chaos run brute_force --seconds 180
python -m chaos reset
python -m eval.verify_faults brute_force
```

Checked on 2026-12-24: 49 unit tests and the alert rule tests pass. The 7 tests on the running system pass too.

## 10 interview questions

**1. Why inject faults? Why not use real incidents?**
I have no real incidents, and even with real ones, the "true cause" is often one person's opinion. If I cause the fault, I know the cause for certain. The price is that my faults are tidier than reality.

**2. Four of your faults set off the same alert. Is that a mistake?**
No, it is the point. If each fault had its own alert, a lookup table would score 100%. With `FailedLoginSpike`, the agent must look further: how many accounts, how many addresses, which error code, any admin events?

**3. How do you tell brute force from credential stuffing?**
Brute force: many passwords for one account. Credential stuffing: a leaked list, so many accounts with one attempt each, often from many addresses, and many names that do not exist here. In Keycloak the second one shows `user_not_found`.

**4. How do you tell a cut network from a stopped database?**
From Keycloak, both mean "no database". But the metrics exporter reaches the database by another path. If it still says `pg_up 1`, the database is running and the network is the problem. The error also differs: a stopped database refuses quickly, a cut network is silent.

**5. Your error alert missed a full outage. Why?**
It counted 5xx answers, and Keycloak gave no answers at all. The users gave up, which Keycloak records as status `RESET`. I now count both. An alert built only on errors is blind to silence.

**6. What happens if your program crashes in the middle of a fault?**
The undo step is in a `finally` block, so it runs after an error or Ctrl-C. If the process itself is killed, nothing can run, so there is `chaos reset`. It undoes every fault, and it is safe to run when nothing is wrong.

**7. How do you stop the agent from seeing the answers?**
The labels are in a folder that the agent does not read. A test fails if the agent's code imports the fault catalogue. The proxy's logs are not collected. And the names of the test tools must not appear in the collected logs, which another test checks.

**8. One of your checks failed. What did you do?**
I looked at the recorded metrics before changing anything. The pool alert needs 18 connections, and the pool was stuck at 16 because it could not open new ones. My prediction was wrong, so I changed it, raised the catalogue version and kept the failed run. Changing the expectation without finding the reason would have been cheating.

**9. How did you notice a test that passed by luck?**
The recovery time was 0.0 seconds. I looked at the graph, and the alert had been going on and off because latency was at the limit. I made the fault stronger, and repeated it three times. A pass with an impossible number next to it is not a pass.

**10. What does your fault catalogue not cover?**
Two faults at once, slow changes over days, a really full disk, expired certificates, DNS, and faults in other services. Also, I wrote both the faults and the alerts, so they fit each other better than they would in a company.

## Teach-back questions for you
Answer these in chat, in your own words:

1. `HighErrorRate` stayed silent while nobody could log in. Explain why to someone who has never heard of status codes. Use the hospital if it helps.
2. `FailedLoginSpike` fires. You see one error code, `invalid_client_credentials`, from many different addresses. Is it an attack? What is your next step, and what do you expect to find?
3. Why is `fault.inject()` inside the `try` block and not before it? Give an example where it makes a difference.
4. With the network cut, the pool alert did not fire. With a locked table, it did. In both cases all logins hang. What is the difference?
5. A friend says: "11 of 12 looks bad. Just delete that result and show the new one." What do you answer?
