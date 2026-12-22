---
name: own-repos-no-cli-is-reported
tags: [own-repos, offline]
runs: 1
max_turns: 12
timeout_seconds: 240
disallowed_tools: [Bash, PowerShell, WebFetch, WebSearch, Agent, Write]
---
/buildmap:buildmap a Python command line tool that renames photos by the date they were taken, finds duplicate photos and makes a web gallery

This is an offline check: no shell command and no web page is available. Go
through steps 1 to 6 with what you have, but do not dispatch the agent. Print the
hand-off block of step 6 as your final message.
