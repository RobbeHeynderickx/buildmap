---
name: own-repos-none-fits-is-reported
tags: [own-repos, offline]
runs: 1
max_turns: 12
timeout_seconds: 240
disallowed_tools: [Bash, PowerShell, WebFetch, WebSearch, Agent, Write]
---
/buildmap:buildmap a Python command line tool that renames photos by the date they were taken, finds duplicate photos and makes a web gallery

This is an offline check: no shell command and no web page is available. Use these
results instead of running step 2 yourself, and treat step 3 as "none found".

- `gh auth status`: signed in.
- The own-repo searches all ran. Together they returned one repo:
  `[{"fullName":"sample-user/zebrasort","description":"solver for sliding tile puzzles","isPrivate":false,"url":"https://github.com/sample-user/zebrasort"}]`
- README of sample-user/zebrasort: "Solves sliding tile puzzles in the browser."

Go through steps 1 to 6, but do not dispatch the agent. Print the hand-off block
of step 6 as your final message.
