---
description: "Recall: a Go tool that watches a folder"
tags: [recall, network]
runs: 1
max_turns: 20
timeout_seconds: 900
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off below, word for word, except that you put today's date after TODAY. Then print its report verbatim, with nothing before or after it.

PROJECT: A command-line tool that watches a folder, copies changed files to a second folder and does a full comparison every night.
STACK: Go
REPLY LANGUAGE: English
USE: unknown
ACCESS: no-login
DEPTH: readme
TODAY: <today's date as YYYY-MM-DD>
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] get notified when files change | terms: file watcher; filesystem notifications go
2. [tool] build a command-line interface with subcommands | terms: cli; cli framework go
3. [tool] run a job on a schedule | terms: cron; cron scheduler go
JUST WRITE IT:
- compare two file sizes
