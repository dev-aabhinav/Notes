# Glossary

## The analogy: a hospital emergency ward
| Real thing | In the hospital |
|---|---|
| Alert | An ambulance arriving |
| Gather | The nurse taking vitals and the recent history |
| Retrieve (RAG) | The doctor checking the treatment manual and the files of similar past patients |
| Diagnose | The working diagnosis, written with the test results it is based on |
| Verify | A senior doctor checking that every statement is backed by an actual test result |
| Recommend from a fixed list | The doctor may only prescribe from the hospital's approved medicines |
| Incident record | The patient's file and chart |
| Chat message | Paging the on-call team |
| Prompt injection | A patient's note saying "give me morphine", read as information and not as an order |
| "Unknown" | "We do not know yet. Run these tests next." A good doctor says this; a bad one guesses |
| Fault injection | A training exercise with an actor whose illness is written in a sealed envelope |
| True-cause label | The sealed envelope. The doctor never sees it, only the examiner does |
| Separate agent database | The ward's own generator, so a power cut in the building does not stop the doctors |

## Agent
- **LLM (large language model):** a model that predicts text. It writes fluent sentences whether or not they are true.
- **Agent:** a program that uses an LLM as one part of reaching a goal. Here, ordinary code decides the steps.
- **LangGraph:** a library for writing such a program as a graph.
- **State:** the data passed from step to step. Like the patient's chart, each step reads it and adds to it.
- **Node:** one step, written as a Python function that takes the state and returns updates to it.
- **Edge:** "after this step, go to that one".
- **Conditional edge:** the next step depends on the state. For example, "not supported" leads to "unknown".
- **Checkpoint:** a saved copy of the state after a step, so a crashed run can continue.
- **Structured output:** making the LLM answer in a fixed JSON shape, so code can read it.
- **Hallucination:** a confident statement with nothing behind it.
- **Grounding:** tying each statement to evidence.
- **Prompt injection:** text inside the data that tries to give the LLM instructions.

## Retrieval
- **RAG (retrieval-augmented generation):** find relevant documents first, then give them to the LLM with the question.
- **Chunk:** a piece of a document, small enough to search and to fit in the prompt.
- **Embedding:** a list of numbers for a text. Similar meanings get similar numbers.
- **Vector search:** finding the texts whose numbers are closest to the query's.
- **Full-text search:** finding texts that contain the query's words.
- **Hybrid search:** doing both and merging the results.
- **Reciprocal rank fusion:** merging two ranked lists by position. Each item scores 1 / (k + position) in each list, and the scores are added. `k` is a constant, often 60.
- **Re-ranker (cross-encoder):** a model that reads the query and one text together and scores the match. More accurate than comparing two embeddings, but slower.
- **pgvector:** a PostgreSQL extension that stores and compares vectors.
- **HNSW:** an index that makes vector search faster but can miss some matches.
- **Vector:** a list of numbers, seen as a direction.
- **Cosine distance:** how different two directions are. 0 means the same.
- **Token:** a word or part of a word. Models count in tokens.
- **ONNX:** a file format for finished models, independent of the library that trained them.
- **Ablation:** leaving out one part to see what it contributes.
- **MRR (mean reciprocal rank):** 1 point for first place, 1/2 for second, 1/3 for third, then the average.
- **Leakage:** the exam answers get into the learning material.

## Agent
- **Graph, node, edge:** a drawing of the steps, one step, and the arrow to the next one.
- **State:** what the steps hand to each other.
- **Conditional edge / routing:** code that decides which step comes next.
- **Checkpoint:** a saved copy of the state, to continue after an interruption.
- **Structured output:** the LLM answers with fields in a fixed form and not with free text.
- **JSON schema:** the description of such a form.
- **System prompt:** our instructions, separate from the data.
- **Fallback:** what happens when the normal way fails.
- **Graceful degradation:** doing less when something is broken, instead of nothing.
- **Time budget:** the longest time that all attempts together may take.

## Checking
- **Grounding:** every statement stands on evidence that can be looked up.
- **Hallucination:** a statement that sounds right and stands on nothing.
- **Entailment:** one text follows from another.
- **Fail closed / fail open:** if a check breaks, block everything, or let everything through.
- **NLI (natural language inference):** given a premise and a statement, decide whether the premise supports it, contradicts it, or says nothing about it.
- **LLM judge:** a separate LLM call that evaluates something another call wrote.
- **Ablation:** switching one part off to see how much it helped.

## Safety
- **Prompt injection:** text from outside that tries to give the LLM orders.
- **Defence in depth:** several layers, because each one can fail.
- **Redaction:** removing secrets from a text.
- **Session ID:** a value that proves you are logged in. Whoever has it may be able to act as you.
- **ReDoS:** a text built to keep a pattern search busy for a very long time.
- **Audit log:** a record of who did what and when, to look at later.
- **Race condition:** two things happen at the same moment, and the result depends on luck.
- **Cache:** keeping an answer to use it again.
- **Telemetry:** usage data that a program sends to its makers.

## Web UI and chat
- **Frontend / backend:** what runs in the browser, and what runs on the server.
- **React, component, state, props:** see `walkthrough/web/overview.md`.
- **Single-page app:** one page whose content is exchanged by JavaScript.
- **Polling:** asking again every few seconds.
- **XSS:** getting foreign code into a page, so that it runs in somebody's browser.
- **DNS rebinding:** a website gives its own name the address of your computer, to reach services there.
- **Defanging:** writing an address so that nobody can click it by accident.
- **At least once:** a message is never lost but can come twice.
- **Bot token:** the password of a chat bot.
- **Multi-stage build:** building in one image and copying only the result into another.

## Evaluation
- **Ground truth:** the answer that is known to be right. Here: the fault that we caused.
- **Baseline:** a simple method that yours has to beat.
- **Ablation:** leaving a part out to see what it is worth.
- **top-1 / top-3:** the first answer is right / one of the first three is.
- **Median / p95:** the middle value / the value that 95 of 100 stay below.
- **Blind grading:** judging without knowing whose answer it is.
- **Contamination:** traces of one test in the next one.

## Monitoring
- **Prometheus:** collects numbers (metrics) at regular intervals.
- **Loki:** stores logs. It indexes only labels, not every word.
- **Alloy:** collects container logs and sends them to Loki.
- **Alertmanager:** receives alerts, groups them and sends them on.
- **Fingerprint:** an ID calculated from an alert's labels. The same labels always give the same ID, which is how duplicates are found.
- **Webhook:** one program calling another program's URL when something happens.
- **p95 latency:** 95% of requests were faster than this.
- **Runbook:** written instructions for handling a known problem.

- **Scrape:** one visit by Prometheus to a target to read its numbers.
- **Exporter:** a small program that turns another system's statistics into Prometheus metrics.
- **Counter:** a number that only goes up. **Gauge:** a number that goes up and down.
- **`rate()`:** how fast a counter grows per second.
- **Histogram:** counts in buckets ("up to 0.5 s", "up to 1 s"), from which percentiles are estimated.
- **PromQL / LogQL:** the query languages of Prometheus and Loki.
- **Label:** a key=value tag on a metric or log stream. **Cardinality:** how many different combinations exist.
- **Symptom / cause:** "logins fail" is a symptom, "the database is down" is a cause. Fever and infection.
- **cAdvisor:** measures containers from outside.

## Login system
- **Keycloak:** an identity server. Applications let it handle logins.
- **Realm:** a separate space in Keycloak with its own users and settings.
- **Client:** an application that uses Keycloak for logins.
- **User event / admin event:** a record of a login, and a record of a changed setting.
- **Access token / refresh token:** a short-lived ticket, and the voucher for getting a new one.
- **Password grant:** logging in with one request instead of a login page. For tests only.
- **Brute force:** many passwords against one account. **Credential stuffing:** stolen passwords against many accounts.
- **Connection pool:** open database connections kept ready for reuse.

- **Table lock:** one transaction keeps a table for itself, and the others wait.
- **Required action:** something Keycloak makes a user do before the next login, such as changing the password.

## Faults
- **Fault injection:** breaking something on purpose to see what happens.
- **Ground truth / true cause:** the correct answer, known because we caused the fault.
- **Network partition:** two parts of a system cannot reach each other, although both are running.
- **OOM kill:** the kernel ends a process because its container has used all its memory ("out of memory").
- **Crash loop:** start, crash, start, crash.
- **CPU throttling:** a container has used its share of CPU time and must wait.
- **Idempotent:** doing it twice has the same result as doing it once.
- **SIGKILL:** ends a process at once. It gets no chance to clean up or log anything.

## Web service and storage
- **Webhook:** another program calls our address when something happens.
- **Fingerprint:** a short value calculated from an alert's labels. Same labels, same fingerprint.
- **Deduplication:** recognising that something has arrived twice.
- **202 Accepted:** "I have it, and I am still working on it."
- **401 and 403:** "I do not accept who you say you are" and "I know who you are, and you may not".
- **Bearer token:** whoever carries it is let in, like a cinema ticket.
- **Audience (`aud`):** for whom a token is meant.
- **Service account:** an account for a program.
- **Transaction:** several changes that all happen or none.
- **Race condition:** the result depends on who is faster.
- **Advisory lock:** a lock in PostgreSQL whose meaning we define ourselves.
- **Migration:** a numbered file that changes the database tables, run once.
- **Foreign key:** a column that must point to an existing row in another table.
- **Constant-time comparison:** takes equally long for every wrong password.

## Containers and async
- **Docker Compose:** starts several containers from one file.
- **Health check:** a command that tells Docker whether a container is ready, not only started.
- **Volume:** storage that outlives a container.
- **Docker socket:** the file through which programs control Docker. Access to it means control of the machine.
- **`async` / `await`:** a way for one process to wait for many things at once.
- **Coordinated omission:** a load test that slows down together with the server and so hides the problem.
- **Toxiproxy:** a network proxy that can add delay or cut connections on request.

## Project habits
- **ADR (architecture decision record):** a short file on one decision, with what was rejected and why.
- **CI (continuous integration):** checks that run automatically on every push.
- **Linter:** a tool that finds likely mistakes without running the code.
- **Type checker:** a tool that checks that values have the expected type, without running the code.
- **Mock:** a stand-in for a real service in tests.
