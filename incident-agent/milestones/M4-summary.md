# M4 summary: the treatment manual and the files of earlier patients

Date: 2026-12-24

## What was built
- **The manual** (`runbooks/`): thirteen runbooks. Ten fit a fault, three never apply.
- **Files of earlier patients** (`past_incidents/`): eight notes. They are invented, and one never applies.
- **The librarian** (`rag/`): writes a question from the evidence, searches by meaning and by words, merges, re-ranks, and puts the three best documents into the patient file.
- **The exam** (`eval/retrieval.py`): thirty written questions and two sets of recorded incidents.

```mermaid
flowchart LR
    E["Alerts and evidence"] --> Q["Question, written by code"]
    Q --> M["By meaning"]
    Q --> W["By words"]
    M --> F["Merge by place"]
    W --> F
    F --> R["Re-rank the best 10"]
    R --> D["Three whole documents"]
```

## The most important result
How often a right document came first, and how often one was among the first three:

| Method | 30 written questions | 10 unseen incidents |
|---|---|---|
| By meaning | 20, 28 | 3, 7 |
| By words | 23, 28 | 6, 7 |
| Merged | 22, 29 | 4, 7 |
| Merged and re-ranked | 27, 28 | 4, 6 |

With the first column alone, I would say "re-ranking improves the search". The second column shows no such gain. **Learn this table. It is your best interview story so far**, because it is about not fooling yourself. The numbers are in `eval/results/2026-12-24T192738Z-retrieval.json`.

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| One section is one chunk | Clear meaning, readable IDs | Needs well-structured documents |
| Search sections, return whole documents | The fix always comes with "how to confirm" | More text for the LLM |
| Code writes the question (ADR 0027) | Free, repeatable, logs cannot steer it | Simple rules miss slow changes, and normal values that matter |
| Exact search without an index (ADR 0006) | Always the right order | Would be slow with millions of rows |
| `onnxruntime` instead of PyTorch (ADR 0005) | A much smaller image | About forty lines of our own to get right |
| Copy found texts into the incident | An old diagnosis stays checkable | Some duplicate text |

## What we learned by testing
- **My memory of a library was out of date.** The type checker complained about `tokenizers`. I told it to be quiet, and the program crashed at the first run. The library has a new interface. The type checker had been right.
- **I read the questions, not only the scores.** The question for a rotated secret did not contain the decisive error name. Start-up messages filled the space. Both were visible at a glance.
- **A test that could not fail.** I changed OR to AND in the word search. It then finds nothing for real incidents, and all tests passed. Now there is one that fails.
- **A false alarm from old logs.** After a longer restart of the database, the log collector read the whole old log again and counted it as new. An alert "log flood" fired with nobody flooding anything. This bug was there since M2. My first check of the repair used a quick restart, which does not trigger the problem, so it proved nothing. Only a database that was down for over a minute showed that the repair works: 15,876 old lines dropped, no alert.
- **The missing normal value.** For a cut network, the best clue is that the monitoring still reaches the database. That is normal, so my question leaves it out. The search finds the wrong runbooks.

## How to run and test
```bash
docker compose up -d --build --wait
```

Break something, wait about a minute and look at `documents` and `search_question`:

```bash
python -m chaos run pool_exhausted --seconds 120
```

```bash
curl -s http://localhost:8000/incidents/1
```

Measure the search yourself (about half a minute after the download):

```bash
python -m rag.models
```

```bash
python -m eval.retrieval
```

Checked on 2026-12-24: 88 unit tests, 13 database tests and 10 tests on the running system pass. Seven deliberate breaks are caught. My embeddings were compared with those of the usual library and were the same.

## 10 interview questions

**1. What is RAG, and why does this project need it?**
Retrieval-augmented generation: look something up first, then let the LLM write with it. The LLM knows Keycloak in general, but not our runbooks or our past incidents. And a found document can be cited and checked.

**2. What is an embedding?**
A list of numbers for a text, here 384. A model was trained so that texts with similar meaning point in a similar direction. Then "find similar text" becomes "find the closest direction", which is only arithmetic.

**3. How did you choose the size of the chunks?**
By structure. Each runbook has five short sections, and one section is one chunk, with the document's title in front. The longest has 119 tokens and the limit is 512. For long text without headings, I would need fixed sizes with overlap.

**4. Why hybrid search?**
Vectors find "connection refused" when I ask for "cannot reach the database". Words find `invalid_client_credentials` exactly. In my measurement, though, merging was not better than the best single search. The collection is tiny, and the runbooks contain the exact error names, which favours words.

**5. How do you merge two rankings?**
With reciprocal rank fusion. Each document gets 1/(60+place) from each list. I do not add the scores, because one is a distance and the other a kind of word count.

**6. Did re-ranking help?**
With short questions, yes: the right document came first in 27 of 30 instead of 22. With real incidents, no. The model was trained on short search questions, and mine are a page of metrics and log lines. That is my explanation. I have not proven it.

**7. Why no HNSW index?**
It is an approximate index: faster, but it can miss the best result. I have 89 rows, and comparing them all takes about a millisecond. I would add it when a measurement shows that the search is slow.

**8. How do you know that evaluation data does not leak into the index?**
There is one function that writes to the index, and it gets files from two folders only. The agent's code may not import the evaluation, a test checks that, and the Docker image does not contain it. The past incidents are invented and not taken from evaluation runs.

**9. Can you tell from the score that nothing fits?**
No. I tried questions without an answer. One got -0.57, while a correct match elsewhere got -7.8. So the search always returns three documents, and the diagnosis has to be able to say "none of these fits".

**10. Six of ten is not good. What would you do next?**
First ask whether it matters: the LLM also sees the evidence itself, and I will measure the diagnosis with and without runbooks. If it matters, I would add the normal values that separate two causes, and keep the test incidents further apart. Then I need *new* test incidents, because I have now looked at these.

## Teach-back questions for you
Answer these in chat, in your own words:

1. I improved the search question with ten incidents and then recorded ten new ones. Why was I not allowed to simply use the first ten for the final number?
2. Someone writes a runbook called "Restart Keycloak" with one section of three pages. What happens in the search, and why?
3. Text A is in 2nd place in both lists. Text B is in 1st place in one list and missing in the other. Which one wins after merging? Calculate it.
4. A colleague says: "The score is 5.2, so this runbook is the right one." What do you answer?
5. The database is healthy, but the network to it is cut. Why does our search find the wrong runbook, and which piece of evidence would have helped?
