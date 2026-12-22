---
description: "Recall: a Python script that reads receipts"
tags: [recall, network]
runs: 1
max_turns: 20
timeout_seconds: 900
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off below, word for word, except that you put today's date after TODAY. Then print its report verbatim, with nothing before or after it.

PROJECT: A script that reads photos of shop receipts and puts the date, shop and total in a spreadsheet.
STACK: Python
REPLY LANGUAGE: English
USE: unknown
ACCESS: no-login
DEPTH: readme
TODAY: <today's date as YYYY-MM-DD>
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] read text from a photo | terms: ocr; ocr python
2. [tool] write Excel files | terms: xlsx; excel xlsx python
JUST WRITE IT:
- find the largest amount in a list
