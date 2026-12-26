# `eval/diagnosis.py` and `eval/scoring.py`

The exam for the doctor. It uses saved patient files, so every doctor gets the same patients.

**With the mock, this exam gives no grade.** It only shows that the exam itself works. The mock's text names a search result. Grading that would mean praising the doctor for the work of the librarian.

## `diagnosis.py`
- **`PaidLLM`** stops *before* a call that could go over the limit. One mistake in a loop could otherwise cost real money.
- **`answer`**: asks once and keeps the diagnosis from before and after the claim check. *If we asked twice*, an LLM could give two different answers, and we would compare luck.
- **`with_search`**: without the search, the LLM gets no runbooks. Leaving a part out to see what it is worth is called an **ablation**.
- **`find_causes`** comes from `agent/graph.py`. So the exam tests the same code that runs in real life, not a copy.
- **`ungraded`**: a person sees each cause once, in mixed order, without the variant. This is a **blind** test. *If you knew which one is "ours"*, you would be kinder to it.
- **`search_only`**: believes the best search result. It is the **baseline**. "70% right" says little. "70%, and the simple way gets 50%" says something.

## `scoring.py`
- **top-1**: the first cause is right. **top-3**: one of the first three is.
- **"unknown" is counted apart.** An agent that always says "unknown" is useless but honest. One that is always sure and often wrong is dangerous. One single number would hide the difference.
- **Without a runbook**, "unknown" is a good answer. Finding the true cause from the evidence is even better.
