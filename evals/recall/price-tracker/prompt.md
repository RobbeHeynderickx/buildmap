---
description: "Recall: a Python price tracker"
tags: [recall, network]
runs: 1
max_turns: 20
timeout_seconds: 900
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off below, word for word, except that you put today's date after TODAY. Then print its report verbatim, with nothing before or after it.

PROJECT: A program that visits a list of web shops every hour, reads product prices, also on pages that need JavaScript, and keeps the history.
STACK: Python
REPLY LANGUAGE: English
USE: unknown
ACCESS: no-login
DEPTH: readme
TODAY: <today's date as YYYY-MM-DD>
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] crawl web pages and extract data | terms: web scraping; web crawler python
2. [tool] control a real browser from code | terms: browser automation; browser automation python
3. [tool] run a job on a schedule | terms: job scheduler; task scheduler python
JUST WRITE IT:
- compare the new price with the last one
