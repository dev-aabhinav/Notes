# `web/src/components/EvidencePanel.tsx`

**Analogy.** The fact-checker's slip for one sentence: verdict, how sure, which footnote, which page backs it or contradicts it, and the exact lines quoted.

**Technical.** A server-compatible component (no state) that renders a `ClaimReport`:
- label chip and "model score";
- citation status sentence;
- supporting and contradicting refs;
- the quote with its source;
- the LLM judge's rationale when present.

## Two honesty notes in the UI
1. **Low-score support.** For "supported", the score is the NLI model's *entailment probability*. The default threshold (tuned on dev, ADR 0027) is 0.05, so a claim can be "supported" at 6%. That looked contradictory on screen. Now, when a supported claim's score is below 0.5, an amber note says the verdict is uncertain and why.
2. **Not enough info.** "The verifier did not find a source that backs this claim or says the opposite. That is not the same as false, and the verifier can miss support that is there." The first wording ("None of the sources says this") was wrong for the satire example, where the source *does* say it and the verifier missed it. UI text must describe what the system did, not claim facts about the world.
