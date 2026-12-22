---
name: own-repos-covers-or-may-cover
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
- The own-repo search returned two repos:
  `[{"fullName":"sample-user/zebrasort","description":"rename photos by exif date","isPrivate":false,"url":"https://github.com/sample-user/zebrasort"},{"fullName":"sample-user/quokkadup","description":"find duplicate photos","isPrivate":true,"url":"https://github.com/sample-user/quokkadup"}]`
- README of sample-user/zebrasort: "Python command line tool. Renames every photo
  in a folder to the date and time it was taken, read from EXIF."

Go through steps 1 to 6, but do not dispatch the agent. Print the hand-off block
of step 6 as your final message.
