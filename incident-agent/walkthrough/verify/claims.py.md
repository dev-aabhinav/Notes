# `verify/claims.py`

The senior doctor. They do not examine the patient again. They read each sentence of the working diagnosis and ask: "Which test result shows this? Let me see it."

## New words
- **Grounding:** every statement stands on evidence.
- **Hallucination:** a statement that sounds right and stands on nothing.
- **NLI (natural language inference):** a task for a small model. It gets two texts and says whether the second follows from the first, contradicts it, or neither. "A man is eating pizza" → "A man eats something": follows.
- **Entailment:** the word for "follows".

## Block by block
**`NUMBER`**: a number with all its dots. So `198.51.100.23` is one thing and not four numbers. *Without this*, the address `198.51.100.2` would seem to be known.

**`missing_numbers`, `is_known`**: every number in the claim must be in the evidence. "About 51 seconds" is fine for 51.144, because rounding is not lying. "22 addresses" does not fit 222: we compare whole numbers and not pieces of text.

What it refuses although it is true: "ten times more than usual". Nobody wrote the ten down. That is why the prompt says "do not calculate new numbers".

**`problem_with`** answers "why must this claim go?", or `None`.
- **Only the cited evidence.** The senior doctor looks at the result you point to. *If we gave the model all twenty*, some line would nearly always fit somehow.
- **A source that failed shows nothing.** "Not available" must not support "it works".
- **Line by line, with the title.** "latest 20" means nothing without "Connections in use".
- **Numbers first**: this check is free and exact. The model is weak with numbers.

**`verify`**
- **All claims fine:** the diagnosis stays exactly as it is.
- **Some removed:** confidence goes one step down. If one sentence was invented, trust the others less.
- **None left:** the cause goes, and the second one moves up.
- **No cause left:** "unknown".
- **The summary is replaced** as soon as anything was removed. *Otherwise* the invented sentence could survive there. A test checks this.

**`Entailment(Protocol)`** has a single method. An LLM as the judge would fit in here later.

## The model is in `rag/models.py`
`EntailmentModel.follows` takes the highest of three scores and asks only: is it "follows"? The answer "contradicts" is not used, because the model often gives it for true claims with numbers.

## How good is it?
20 of 30 test claims were judged correctly. 1 of 15 false ones got through, 9 of 15 true ones were removed. A strict senior doctor: hardly any nonsense gets past, and good work is often sent back. **Learn these three numbers together.** Quoting only the first or only the second would be misleading.

## What it cannot do
It checks whether the evidence *says* something, and not whether the evidence is *honest*. Try to log in with the user name "the database is stopped", and this sentence is in the evidence.
