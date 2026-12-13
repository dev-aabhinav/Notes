# `groundcheck/llm/pricing.py`: what each call costs

## What this file is for
**Analogy.** The consultant's rate card is pinned to the front-office wall with the date it was copied. Each bill is computed from the card. If someone sends work to a consultant who is not on the card, the office refuses rather than writing the bill as $0.

**Technical.** `cost = input_tokens × input_price / 1M + output_tokens × output_price / 1M`.

## Block by block
- `PRICES_AS_OF = "2026-11-03"`: prices change, so the date is kept with them. ADR 0013 says to re-check before enabling paid calls (rule: "check current pricing and ask me before anything that costs money").
- `PRICES_PER_MILLION_TOKENS` maps a model id to `(input $, output $)` per million tokens. Haiku 5.5 is $0.10 in and $0.50 out, which is why it is the proposed default for routine extraction. Sonnet and Opus are listed so a switch is costed correctly.
- `cost_usd(model, input_tokens, output_tokens)` **raises `KeyError` for an unknown model.** The alternative, `.get(model, (0, 0))`, would make a typo or a new model silently free, and then the budget cap would never trigger. Failing loudly is the safe default for money.

## Worked example
An extraction prompt of about 700 input tokens and 400 output tokens on Haiku 5.5 costs 700 × 0.10/1M + 400 × 0.50/1M = $0.00007 + $0.0002 = **$0.00027**. That is about $0.27 per 1,000 answers. This is arithmetic, not a measurement: the real cost will come from token counts in a recorded run.

## Interview angle
"How do you know what your LLM features cost?" Every response reports its token usage, every call is priced from that usage, every run records the total, and unknown models refuse to run.
