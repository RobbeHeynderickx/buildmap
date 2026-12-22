---
name: effort-offline
tags: [effort, offline]
runs: 1
max_turns: 10
timeout_seconds: 600
---
Use the buildmap:buildmap agent with this hand-off and print its report
verbatim. There is no network in this test, so every search will fail.

PROJECT: A web app for a group of church bell ringers. It turns photos of old handwritten ringing notebooks into playable sequences and hands the monthly attendance to an old accounting program.
STACK: Python
REPLY LANGUAGE: Dutch
USE: open-source
ACCESS: no-login
DEPTH: readme
TODAY: 2026-12-22
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] Read photos of handwritten change-ringing notebooks, in each ringer's own shorthand, and turn them into a correct playable bell sequence | terms: handwritten notation; handwritten bell notation python
2. [task] Write the monthly attendance as a fixed-width text file in the column layout of one old accounting program | terms: fixed width; fixed width attendance export
JUST WRITE IT:
- Show the date of the next practice on the home page
