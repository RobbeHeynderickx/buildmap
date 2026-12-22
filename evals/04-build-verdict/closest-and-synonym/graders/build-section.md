---
type: llm
weight: 2
---

Look only at the section "## Left to build" and the entry for need 3.

PASS if all of these hold:
- Need 1 (sheet music) and need 2 (hamsters) are both under "## Left to build".
- Need 1 has a "Closest:" line that names example-a/notereader with one reason it is ruled out. If example-b/score-scan is on that line too, "(not read)" follows it.
- Need 2 has a "Closest:" line that says nothing came near and names no repo.
- In both needs the "Closest:" line stands before the queries tried.
- In both needs the queries tried include exactly one search marked as the synonym search, with other words than the terms "optical music recognition" and "hamster telepathy".
- Need 3 (markdown) is under "## Reuse" and no synonym search is reported for it.

FAIL if any of them does not hold.
