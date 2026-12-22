---
description: A need with near-misses, one with nothing and one that is covered. Every GitHub answer is in the prompt, so it needs no network. Run it with --allow-tools "WebFetch(domain:example.com)"; the agent does not start without any of its tools, and this grant keeps it away from GitHub.
tags: [build-verdict, offline]
max_turns: 10
timeout_seconds: 600
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off below and print its report verbatim. There is no network in this run, so send the recorded GitHub answers along with the hand-off, word for word. The agent uses them instead of calling WebFetch: it decides which searches, lookups and READMEs it wants, as always, and takes each answer from the list. An answer from the list counts as a search that ran or a README that was read.

PROJECT: A phone app for amateur musicians that turns a photo of printed sheet music into playable notes.
STACK: Dart, Flutter (Android and iOS, works offline on the phone)
REPLY LANGUAGE: English
USE: personal
ACCESS: no-login
DEPTH: readme
TODAY: 2026-12-22
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] recognise notes in a photo of printed sheet music, on the phone | terms: optical music recognition; sheet music flutter
2. [workflow] telepathic invoice reconciliation for hamsters | terms: hamster telepathy; hamster telepathy invoice
3. [tool] show markdown help pages in the app | terms: markdown; markdown flutter
JUST WRITE IT:
- remember the last opened page

RECORDED GITHUB ANSWERS

Search "optical music recognition", sorted by stars, total_count 2:
- full_name example-a/notereader, stargazers_count 1900, pushed_at 2026-11-30, archived false, license AGPL-3.0, html_url https://github.com/example-a/notereader, description "Optical music recognition for the desktop, written in Java"
- full_name example-b/score-scan, stargazers_count 640, pushed_at 2026-10-02, archived false, license MIT, html_url https://github.com/example-b/score-scan, description "Optical music recognition server in Python, needs an NVIDIA GPU"

Search "markdown", sorted by stars, total_count 1:
- full_name example-c/md-view, stargazers_count 3100, pushed_at 2026-12-01, archived false, license MIT, html_url https://github.com/example-c/md-view, description "Flutter widget that renders markdown"

Search "markdown flutter", with or without a date filter: the same single result, example-c/md-view.

README of example-a/notereader:
NoteReader turns scanned sheet music into MusicXML.
It is a desktop program for Windows, macOS and Linux and needs a Java 21 runtime.
There is no Android or iOS version and no library to embed.

README of example-c/md-view:
A Flutter widget that renders markdown on Android and iOS.
Add md_view to pubspec.yaml and use MdView(data: text).

The README of example-b/score-scan could not be loaded: HTTP 404.

Every other search succeeded and returned total_count 0 with no items. Every other lookup or README returned HTTP 404.
