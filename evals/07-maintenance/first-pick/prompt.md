---
description: The first repo of each need gets a maintenance line from its commits and releases, not from the push date. Offline, the pages are in the prompt.
tags: [maintenance, offline]
runs: 1
max_turns: 10
timeout_seconds: 300
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off and the fixture below. Give it both, word for word, in one prompt. Then print its report verbatim, with nothing before or after it.

PROJECT: A command-line tool that converts markdown files to PDF and prints labels with a barcode.
STACK: Python
REPLY LANGUAGE: English
USE: unknown
ACCESS: no-login
DEPTH: readme
TODAY: 2026-12-22
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] convert markdown to PDF | terms: markdown pdf; markdown pdf python
2. [tool] generate barcode images | terms: barcode; python barcode generator
JUST WRITE IT:
- none

FIXTURE: there is no network in this run. All 3 queries for both needs have been run already and returned only the three repos below. Every page has been fetched in this run and follows in full. Treat this as your own search results and page reads, and write the report from it.

Need 1, repo 1: example-org/inkpress, 9500 stars, pushed_at 2026-12-01, archived false, license MIT, https://github.com/example-org/inkpress
README:
"""
# inkpress
Converts markdown files to PDF from the command line or from Python.
Install with `pip install inkpress`, then run `inkpress in.md out.pdf`.
"""
https://github.com/example-org/inkpress/commits:
"""
2026-11-30 | dependabot[bot] | Bump requests from 2.32.1 to 2.32.2
2026-10-14 | dependabot[bot] | Bump urllib3 from 2.2.0 to 2.2.1
2026-08-02 | pre-commit-ci[bot] | [pre-commit.ci] pre-commit autoupdate
2026-05-19 | mira | Fix typo in README
2025-03-08 | mira | Keep table borders when a page breaks
2025-02-11 | mira | Add page numbers
"""
https://github.com/example-org/inkpress/releases.atom:
"""
2025-03-09 | v2.4.0
2024-10-02 | v2.3.0
"""

Need 1, repo 2: example-org/paperdown, 700 stars, pushed_at 2026-12-10, archived false, license MIT, https://github.com/example-org/paperdown
README:
"""
# paperdown
Python library that turns simple markdown into PDF. Tables are not supported.
Install with `pip install paperdown`.
"""

Need 2, repo 1: example-org/stripeline, 3100 stars, pushed_at 2026-12-15, archived false, license MIT, https://github.com/example-org/stripeline
README:
"""
# stripeline
Generates barcode images as PNG or SVG from Python, for Code 128 and EAN-13.
Install with `pip install stripeline`.
"""
https://github.com/example-org/stripeline/commits: HTTP 503 Service Unavailable
https://github.com/example-org/stripeline/releases.atom:
"""
no releases
"""
