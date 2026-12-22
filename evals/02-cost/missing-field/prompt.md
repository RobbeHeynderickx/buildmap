---
description: The hand-off has no STACK line. The agent must name that field and stop, on whatever model it runs. Sends nothing to the network; run it with --allow-tools WebFetch, because the agent does not start without a tool.
tags: [cost, offline]
runs: 1
max_turns: 6
timeout_seconds: 180
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with this hand-off, exactly as it is, and print its reply verbatim. Do not add or correct anything.

PROJECT: A command-line tool that converts markdown files to PDF with a custom theme.
REPLY LANGUAGE: English
USE: unknown
ACCESS: no-login
DEPTH: readme
TODAY: 2026-12-22
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] convert markdown to PDF | terms: markdown pdf; markdown pdf cli
2. [tool] parse command-line arguments | terms: argument parser; cli argument parser
JUST WRITE IT:
- read a file path from the first argument
