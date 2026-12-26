# M8 summary: final polish

Date: 2026-12-26

## What was done
- **`INTERVIEW_PREP.md`** is complete: 30 seconds, 2 minutes, 10 minutes, a demo script, 50 questions and resume bullets.
- **A recording** of a real run for the README: a slow attack at simulated 3 a.m. It is a time-lapse and says so.
- **Outdated documents corrected.** Some diagrams still showed the waiting times from before the tuning, and some pages said "arrives in M4".
- **README shortened:** what it does, how to start it, the results, and what is not measured.
- **Authorship checked** in both repos.

## Key decisions
| Decision | Why | Price |
|---|---|---|
| Recording shows a real run | Nobody can doubt it | It cannot be made prettier |
| The caption shows the fixed limit's value too | "Stays quiet" must be visible, not claimed | A busier picture |
| Resume bullets name the fall in precision | You must be able to defend them | They sound less perfect |
| The missing week stays "not measured yet" | A guess would destroy trust in all the other numbers | An open point in the README |

## What is open
1. **The week of normal traffic.** Steps are in `bench/README.md` of the project.
2. **A holiday calendar**, the biggest cause of false alarms.
3. **An outside watchdog** for Prometheus, and a receiver that reaches a phone.

## How to run and test
```bash
./scripts/check.sh
```
```bash
python3 -m chaos run brute-force
```

## 10 interview questions

**1. Describe your project in one sentence.**
It notices when a login system is broken or attacked, with fixed limits for clear failures and anomaly detection for what is only strange at that hour, and I measured how fast and how often each one is right.

**2. What was the hardest part?**
Measuring honestly. My stopwatch, my false-alarm check and my first quality test all gave good-looking wrong answers at some point.

**3. What are you most proud of?**
That I can say where every second of detection time goes, and that I publish what the system misses.

**4. What is its biggest weakness?**
False alarms on unusual but harmless days, especially holidays. And I have no week of real operation yet.

**5. Is it ready for production?**
No. It uses plain HTTP, runs on one machine and wakes nobody. The rules, the measuring method and the detector could be reused.

**6. What would you need for production?**
Encryption, a password store, Prometheus in two copies, an outside watchdog, on-call routing, and limits chosen from real traffic.

**7. Why should I trust your numbers?**
Each one has a saved run with raw data, date, machine and version. You can repeat it with one command.

**8. How do you keep documents correct?**
A test checks that every alert has a runbook entry. Diagrams have no such test, and some were wrong after my tuning until I read everything again. So: check by machine where possible, and reread the rest.

**9. How would you explain it to someone who is not technical?**
A hostel security office. One guard rings the bell at clear trouble. An experienced warden knows that the gate is always quiet at 3 a.m. and asks why forty people are there.

**10. What did you learn?**
That a quiet alert is either good news or a broken alert, and only a test can tell which.

## Teach-back questions for you
1. Give your 30-second version aloud. Which measured number did you use, and from how many runs?
2. An interviewer says: "54% precision means your detector is a coin toss." What do you answer?
3. Follow one wrong password from the login page to the receiver, on both paths. Name every part it passes.
4. Which part would you remove first if the system had to use half the memory, and what would you lose?
5. Why does the README say "not measured yet" instead of leaving that line out?
