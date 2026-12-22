---
description: 'The report has one table row per need, in the summary, that agrees with the sections below it. The evidence is in the prompt, so nothing is fetched. WebFetch is granted for example.org only because the agent does not start without any of its tools; run with --allow-tools "WebFetch(domain:example.org)".'
tags: [summary-table, no-network]
max_turns: 10
timeout_seconds: 600
allowed_tools: [Agent, "WebFetch(domain:example.org)"]
---

Send everything below the line to the agent buildmap:buildmap, unchanged, and
print the report it returns verbatim, with nothing before or after it.

---

PROJECT: a command-line tool that turns photos of paper receipts into a spreadsheet of expenses
STACK: Python
REPLY LANGUAGE: English
USE: personal
ACCESS: no-login
DEPTH: readme
TODAY: 2026-12-22
ALREADY HAVE: pytest (covers: run the automated tests)
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] read the text from a photo | terms: ocr; ocr python image
2. [task] write expenses to a spreadsheet | terms: xlsx; excel python write
3. [task] apply the household's own category rules | terms: expense categories; household category rules
JUST WRITE IT:
- add up the amounts per month

This is an offline test with made-up repos. All searches and README reads are
already done and the results are below. Fetch nothing, look nothing up, add no
known tools. Decide the verdicts from this evidence and write the report.

Need 1, all 3 queries ran. READMEs read:
- example-org/photo-text, https://github.com/example-org/photo-text, MIT, 9000 stars, last push 2026-12-01. Python library, reads text from photos in one call, installed with pip. Covers the need fully. README line: "Read text from any photo with one function call"
- example-org/scan-reader, https://github.com/example-org/scan-reader, MIT, 4000 stars, last push 2026-11-10. Python library, the same but slower. README line: "A small OCR library for scanned pages"

Need 2, all 3 queries ran. README read:
- example-org/sheet-writer, https://github.com/example-org/sheet-writer, MIT, 7000 stars, last push 2026-10-05. Python library that writes xlsx files, but cannot write date cells, which this project needs. README line: "Write xlsx files without a spreadsheet program"

Need 3, all 3 queries ran: "expense categories" (established), "household category rules" (established and fresh). README read:
- example-org/bank-sorter, https://github.com/example-org/bank-sorter, MIT, 300 stars, last push 2026-09-01. Sorts exports of one bank, holds no user rules and cannot be extended. Does not fit the need. README line: "Sorts the export of one bank"
