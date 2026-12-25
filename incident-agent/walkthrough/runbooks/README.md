# `runbooks/` and `past_incidents/`

The doctor's manual, and the files of earlier patients. They are plain Markdown, because people must be able to read and correct them.

**The five sections of a runbook**
- **Symptoms:** what you see first.
- **How to confirm:** which evidence proves it. This is the part the diagnosis will need most.
- **Not to be confused with:** the neighbours. Four faults set off the same alert, `FailedLoginSpike`, so the difference is more important than the similarity.
- **Fix**, and also what does *not* help. In a real incident, people lose time with a restart that cannot work.
- **Afterwards:** how to prevent it.

**Past incidents** have three sections: what happened, the real cause, what helped. They are **invented**. They say so in their README, and you must say so too if somebody asks.

**Three runbooks and one note do not fit any fault.** Without them, the search could hardly go wrong, and measuring it would be pointless.

**Two faults have no runbook:** the CPU limit and the log flood. This is how we test later whether the agent admits that it does not know. A test searches all documents for words that would give them away.

**What is biased:** I wrote the faults and the runbooks, so they match well. Real runbooks are older, longer and partly wrong.
