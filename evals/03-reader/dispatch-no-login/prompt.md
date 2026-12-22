---
max_turns: 6
timeout_seconds: 180
allowed_tools: [Skill, Agent]
runs: 1
---
Use the buildmap skill, but do only its step 6. Steps 1 to 5 are done and the
checkpoint is answered. This is the finished block. A field is missing on
purpose: do not add it, do not repair anything, send the block exactly as it is.
Then print the agent's reply and stop. Skip step 7.

```
PROJECT: a small tool that converts spreadsheets to calendar files
STACK: Python
REPLY LANGUAGE: English
USE: personal
ACCESS: no-login
DEPTH: readme
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] read spreadsheets | terms: xlsx; python excel reader
JUST WRITE IT:
- none
```
