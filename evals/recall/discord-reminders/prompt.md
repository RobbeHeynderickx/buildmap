---
description: "Recall: a Discord bot in TypeScript"
tags: [recall, network]
runs: 1
max_turns: 20
timeout_seconds: 900
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off below, word for word, except that you put today's date after TODAY. Then print its report verbatim, with nothing before or after it.

PROJECT: A chat bot for a study group on Discord that stores deadlines and posts a reminder every morning.
STACK: TypeScript, Node.js
REPLY LANGUAGE: English
USE: unknown
ACCESS: no-login
DEPTH: readme
TODAY: <today's date as YYYY-MM-DD>
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] connect a bot to Discord | terms: discord bot; discord api typescript
2. [tool] run a job on a schedule | terms: cron; cron node
3. [tool] store data in a SQLite file | terms: sqlite; sqlite node
JUST WRITE IT:
- format the reminder text
