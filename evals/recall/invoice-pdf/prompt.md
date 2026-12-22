---
description: "Recall: a Python service that makes PDF invoices"
tags: [recall, network]
runs: 1
max_turns: 20
timeout_seconds: 900
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off below, word for word, except that you put today's date after TODAY. Then print its report verbatim, with nothing before or after it.

PROJECT: A small service that fills an invoice template with order data, saves it as a PDF and exports a monthly spreadsheet.
STACK: Python
REPLY LANGUAGE: English
USE: unknown
ACCESS: no-login
DEPTH: readme
TODAY: <today's date as YYYY-MM-DD>
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] turn HTML and CSS into a PDF | terms: html pdf; html to pdf python
2. [tool] fill in text templates | terms: template engine; template engine python
3. [tool] write Excel files | terms: xlsx; excel xlsx python
JUST WRITE IT:
- add up the order lines
