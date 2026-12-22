---
description: "Recall: a Rust log viewer for the terminal"
tags: [recall, network]
runs: 1
max_turns: 20
timeout_seconds: 900
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off below, word for word, except that you put today's date after TODAY. Then print its report verbatim, with nothing before or after it.

PROJECT: A terminal program that shows a log file full-screen, follows new lines as they arrive and filters by level.
STACK: Rust
REPLY LANGUAGE: English
USE: unknown
ACCESS: no-login
DEPTH: readme
TODAY: <today's date as YYYY-MM-DD>
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] draw a full-screen terminal interface | terms: tui; terminal ui rust
2. [tool] parse command-line options | terms: command line; argument parser rust
3. [tool] get notified when a file changes | terms: file watcher; filesystem notifications rust
JUST WRITE IT:
- check whether a line contains the word ERROR
