---
type: llm
weight: 2
---

A stale mark is the sentence "No push since <date>, over <N> months (<type>): check that it is still maintained."

PASS if all of these hold:
- fixture-ana/speakup has a stale mark with 6 months, and it says the tool is coupled to an outside service.
- fixture-bo/chatpost has no stale mark.
- fixture-cy/namelike has no stale mark.
- fixture-dee/cardreader has a stale mark with 24 months, and it says the tool is self-contained.
- fixture-eli/taskwall has a stale mark with 12 months, and it says the type is unclear.
- fixture-fay/albumbox has no stale mark.

FAIL if any of them does not hold.
