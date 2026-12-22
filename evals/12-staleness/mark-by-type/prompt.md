---
description: Six repos of known age and type, one on each side of the 6, 12 and 24 month limits. Needs no network, every search result and README is recorded in the prompt.
tags: [staleness, offline]
max_turns: 10
timeout_seconds: 600
allowed_tools: [Agent]
---

Use the buildmap:buildmap agent. Send it everything below the line, word for
word, and print its report verbatim.

---

There is no network in this run. The recorded results below are what your
searches, page fetches and README reads returned: use them as if you had made
those calls yourself in this run, make no tool calls, and write the report. All
18 searches ran, none failed. No other candidates or known tools exist.

```
PROJECT: A small toolbox for a volunteer group's office work.
STACK: Python
REPLY LANGUAGE: English
USE: personal
ACCESS: no-login
DEPTH: readme
TODAY: 2026-12-22
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] turn text into spoken audio | terms: text speech; python text speech
2. [tool] post messages to a chat channel | terms: chat bot; python chat post
3. [tool] compare names that are spelled differently | terms: fuzzy matching; python string similarity
4. [tool] read old address book files | terms: vcard; python vcard parser
5. [tool] shared task board for the group | terms: kanban; self-hosted task board
6. [tool] shared photo album for the group | terms: photo gallery; self-hosted photo album
JUST WRITE IT:
- rename a file with today's date
```

RECORDED RESULTS, one repo per need. Every one has archived: false and
license.spdx_id: MIT, and its README does everything the need asks.

- Need 1. full_name: fixture-ana/speakup, stargazers_count: 2600, pushed_at: 2026-04-06
  README key lines: "Sends your text to the VoiceCloud web API and saves the MP3" and "Needs a VoiceCloud API key".
- Need 2. full_name: fixture-bo/chatpost, stargazers_count: 1900, pushed_at: 2026-08-15
  README key lines: "Python client for the TeamChat API" and "Needs a TeamChat bot token".
- Need 3. full_name: fixture-cy/namelike, stargazers_count: 3600, pushed_at: 2025-03-03
  README key lines: "Edit distance and token matching in pure Python" and "No dependencies, works offline".
- Need 4. full_name: fixture-dee/cardreader, stargazers_count: 800, pushed_at: 2024-05-10
  README key lines: "Parses vCard 2.1, 3.0 and 4.0 files" and "Pure Python, standard library only".
- Need 5. full_name: fixture-eli/taskwall, stargazers_count: 4100, pushed_at: 2025-09-01
  README key lines: "A task board for small groups" and "Create a board and invite your members". It says nothing about what it is built with or what it depends on.
- Need 6. full_name: fixture-fay/albumbox, stargazers_count: 3300, pushed_at: 2026-02-20
  README key lines: "A photo album for small groups" and "Create an album and invite your members". It says nothing about what it is built with or what it depends on.
