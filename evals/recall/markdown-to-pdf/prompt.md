---
description: "Recall: a Node.js tool that turns markdown into PDF"
tags: [recall, network]
runs: 1
max_turns: 20
timeout_seconds: 900
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off below, word for word, except that you put today's date after TODAY. Then print its report verbatim, with nothing before or after it.

PROJECT: A command-line tool that converts markdown files to PDF with a custom theme and converts again when a file changes.
STACK: Node.js
REPLY LANGUAGE: English
USE: unknown
ACCESS: no-login
DEPTH: readme
TODAY: <today's date as YYYY-MM-DD>
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] convert markdown to PDF | terms: markdown pdf; md to pdf cli
2. [tool] watch files for changes | terms: file watcher; watch files node
3. [tool] parse command-line options | terms: command line; cli options parser
JUST WRITE IT:
- read the theme name from a settings file
