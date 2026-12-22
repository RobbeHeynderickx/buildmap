---
description: A full scan with nobody to answer says so on its first line, saves one report, keeps the report format and recommends only repos it read.
tags: [core, network]
runs: 1
max_turns: 80
timeout_seconds: 1200
allowed_tools: [Read, Glob, Grep, Skill, Agent, WebFetch, Write]
---

/buildmap:buildmap a command-line tool in Go that watches a folder, converts every new markdown file to PDF with a custom theme and emails the PDF to a list of subscribers. No login, README only.
