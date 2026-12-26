# `agent/recommend.py` and `agent/actions.py`

The hospital's list of approved medicines, and the pharmacist who compares each prescription with it.

**`Action(StrEnum)`**: a fixed list of names that are also ordinary text. Something that is not in the list cannot become an `Action`.

**`recommend`** knows four cases, in this order:
1. Unknown cause: call a person.
2. Action not on the list: call a person.
3. Low confidence: call a person.
4. Otherwise (the claim check ran before): the action of the first cause.

**Why code and not the prompt?** The prompt says "choose only from this list" too. But a prompt is a request, and code is a rule. If a log line tricks the LLM into "delete_all_users", the result is the same as for a typing error: call a person.

**Why is the invented action not shown?** It could be text from an attacker, and somebody who is tired at 3 a.m. might follow it.

**Why `top.action not in list(Action)`?** The names must match exactly. `"no_action "` with a space is refused as well. Being generous here would mean guessing what was meant.

**`DESCRIPTIONS`** goes into the prompt. A test makes sure that no action is without one.
