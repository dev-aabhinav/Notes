# `tests/test_verify.py`, and the new tests in `tests/integration/test_agent.py`

**`test_verify.py`**: number rules, removing claims, and secrets. `TrustingEntailment` says yes to everything that does not contain the word "invented". So these tests check *our rules* and not the model.

**`test_a_wrong_number_is_enough_to_remove_a_claim`** was added late. I had switched off the number check on purpose, and all tests stayed green: the function was tested, but not that anybody *calls* it.

**`test_a_long_line_cannot_keep_the_search_busy`**: nine kinds of nasty lines with up to 200,000 characters.

**The obedient LLM** (`test_an_obedient_llm_can_still_do_no_harm`): we do not ask "does the LLM fall for the attack?", because nobody can promise that it never will. We assume that it does, and look at what comes out. Five attacks, always "call a person".

**The budget tests** use a price that would be absurd in reality, so that one cent is reached quickly.
