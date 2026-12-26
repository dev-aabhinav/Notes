# `tools/redact.py`

Blackens secrets before a file leaves the ward.

**`PATTERNS`** is a list of **regular expressions**, descriptions of how a secret looks: private keys, login tokens, `password=...`, passwords in addresses, values of database queries, and email addresses.

**Why database values?** PostgreSQL writes `$2 = 'b9cb...'` into its log during a fault. I saw it in our recorded incidents: some of these are session IDs, and with one of those you may be able to take over somebody's login.

**`(?!usually\s|...)`**: our own statistics contain `invalid_token: usually 0`. That looks like a password after "token:". *Without this exception*, we would blacken our evidence.

**The limits such as `{1,64}`** are the most important detail. The first version had none. For a word with 100,000 letters, the search tried a start at every letter and ran to the end each time: billions of steps. Anyone who can write into a log could have stopped the agent. This is called **ReDoS**. My own test for long evidence hung, and that is how I found it.

**`redact_all`** does the same inside lists and dictionaries.

**It is used twice:** in `tools/gather.py` before anything is stored, and in `agent/prompt.py` before anything is sent. So applying it twice must change nothing, and a test checks that.

**What it cannot do:** "my password is sunshine" has no recognisable form. Patterns reduce the risk and do not remove it.
