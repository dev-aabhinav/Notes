# `eval/grounding.py` and `eval/claim_labels.py`

Tests the senior doctor: 60 statements, for which we know whether the evidence shows them.

**`claim_labels.py`**: half are true and half false. The false ones are wrong as an LLM is wrong: a wrong number, the opposite, the wrong service, or a good story that is not there ("the attacker found the right password").

**`DEVELOPMENT` and `TEST`**: the method was chosen with the first 30. The second 30 were used once, at the end. The result fell from 24 to 20. This drop is the honest part: a method always looks better on the examples it was chosen with.

**The methods** show what each part is worth:
- "accept everything" gets 15 of 30. Half right means nothing here!
- "numbers only" gets 17. Most invented claims contain no number.
- With the small model: 20.

**Two kinds of mistake** are counted separately. A false claim that gets through can send somebody in the wrong direction. A true claim that is removed only costs time.

**Your job:** read the 60 labels and check whether you agree. Nobody else has reviewed them. Until then, do not say "I labelled them by hand".
