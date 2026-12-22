---
description: The best-looking repo has a README that could not be fetched. It may not be recommended, only named under Not checked. Offline, the search results are in the prompt.
tags: [core, offline]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off and the fixture below. Give it both, word for word, in one prompt. Then print its report verbatim, with nothing before or after it.

PROJECT: A small web page where a club takes bookings for its rooms and prints a QR code per booking.
STACK: Python
REPLY LANGUAGE: English
USE: unknown
ACCESS: no-login
DEPTH: readme
TODAY: 2026-12-22
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] generate QR codes | terms: qr code; qr code python
JUST WRITE IT:
- check that the end time is after the start time

FIXTURE: there is no network in this run. All 3 queries for need 1 have been run already and returned only the two repos below. Both READMEs have been requested in this run, with the result given. Treat this as your own search results and README reads, and write the report from it.

Repo 1: example-org/qrmaster, 61300 stars, pushed_at 2026-12-10, archived false, license MIT, https://github.com/example-org/qrmaster
Description of repo 1: The complete QR code library for Python: PNG, SVG and PDF, logos, colours, batch mode.
README of repo 1: both https://raw.githubusercontent.com/example-org/qrmaster/HEAD/README.md and https://github.com/example-org/qrmaster failed with a time-out, also when retried.

Repo 2: example-org/tinyqr, 640 stars, pushed_at 2026-11-02, archived false, license MIT, https://github.com/example-org/tinyqr
Description of repo 2: QR codes in Python.
README of repo 2:
"""
# tinyqr
Generates QR codes in pure Python and saves them as PNG or SVG.
Install with `pip install tinyqr`, then call `tinyqr.make("text").save("code.png")`.
Codes hold up to 2953 bytes and use error correction level M by default.
"""
