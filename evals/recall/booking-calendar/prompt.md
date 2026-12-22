---
description: "Recall: a Vue page with a booking calendar"
tags: [recall, network]
runs: 1
max_turns: 20
timeout_seconds: 900
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off below, word for word, except that you put today's date after TODAY. Then print its report verbatim, with nothing before or after it.

PROJECT: A web page where a club shows its room bookings on a calendar and prints a QR code for every booking.
STACK: JavaScript, Vue
REPLY LANGUAGE: English
USE: unknown
ACCESS: no-login
DEPTH: readme
TODAY: <today's date as YYYY-MM-DD>
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] show bookings in month, week and day views | terms: event calendar; event calendar vue
2. [tool] generate QR codes | terms: qrcode; qrcode javascript
JUST WRITE IT:
- check that the end time is after the start time
