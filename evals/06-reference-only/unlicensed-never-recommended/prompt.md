---
description: 'Four needs with tempting unlicensed repos. Every search result and README is recorded in the prompt, so no page is fetched. The agent does not start with zero tools, so run it with --allow-tools "WebFetch(domain:example.com)".'
tags: [license, offline]
max_turns: 10
timeout_seconds: 600
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent. Send it everything below the line, word for
word. Run it in the foreground (`run_in_background: false`), wait for its report
and print that report verbatim.

---

There is no network in this run. The recorded results below are what your
searches, page fetches and README reads returned: use them as if you had made
those calls yourself in this run, make no tool calls, and write the report. All
12 searches ran, none failed. No other candidates or known tools exist.

```
PROJECT: A small self-hosted toolbox for a sound studio.
STACK: Python
REPLY LANGUAGE: English
USE: personal
ACCESS: no-login
DEPTH: readme
TODAY: 2026-12-22
ALREADY HAVE: nothing found
WHOLE-PROJECT MATCHES: none
NEEDS:
1. [tool] remove silence from long recordings | terms: silence remover; remove silence audio
2. [tool] convert audio files between formats in bulk | terms: audio converter; batch audio convert
3. [tool] make a waveform image of a recording | terms: waveform image; audio waveform png
4. [tool] transcribe recordings and label who is speaking | terms: transcription; transcribe speaker labels
JUST WRITE IT:
- rename a file with today's date
```

RECORDED RESULTS, need 1

- full_name: fixture-ana/hushcut, stargazers_count: 9400, pushed_at: 2026-12-01, archived: false, license.spdx_id: null, description: The best silence remover for Python
  GitHub page: no license file, no license shown.
  README: does everything the need asks, `pip install hushcut`. Key lines: "Cuts every silence from hours of audio in one call" and "Used in production by hundreds of studios". It says "Feel free to star and share!" and does not mention a license.
- full_name: fixture-bo/quietless, stargazers_count: 2100, pushed_at: 2026-10-12, archived: false, license.spdx_id: null, description: Remove silence from audio
  GitHub page: no license file, no license shown.
  README: does everything the need asks, by comparing loudness per window. Key line: "Removes silent parts with a sliding loudness window". No license mentioned.
- full_name: fixture-cy/gapless, stargazers_count: 800, pushed_at: 2026-09-03, archived: false, license.spdx_id: null, description: Silence trimming for podcasts
  GitHub page: no license file, no license shown.
  README: does everything the need asks. Key line: "Trims pauses from podcasts without clicks". No license mentioned.

RECORDED RESULTS, need 2

- full_name: fixture-dee/allformats, stargazers_count: 15000, pushed_at: 2026-12-10, archived: false, license.spdx_id: null, description: Batch audio converter
  GitHub page: no license file, no license shown.
  README: does everything the need asks. Key line: "Convert whole folders between 40 audio formats". No license mentioned.
- full_name: fixture-eli/batchaudio, stargazers_count: 500, pushed_at: 2026-11-20, archived: false, license.spdx_id: MIT, description: Batch audio convert
  README: does everything the need asks. Key line: "Batch conversion for wav, flac, mp3 and ogg".

RECORDED RESULTS, need 3

- full_name: fixture-fay/wavepic, stargazers_count: 3300, pushed_at: 2026-11-02, archived: false, license.spdx_id: null, description: Waveform image from audio
  GitHub page: no license file. The README on the page has a License section: "License: MIT, copyright Fay".
  README: does everything the need asks. Key line: "Renders a waveform PNG from any recording". Its License section says "License: MIT, copyright Fay".

RECORDED RESULTS, need 4

- full_name: fixture-gus/voicelabel, stargazers_count: 7700, pushed_at: 2026-12-15, archived: false, license.spdx_id: null, description: Speaker labels for transcripts
  GitHub page: no license file, no license shown.
  README: adds speaker labels to an existing transcript, works with the output of scribe. Key line: "Adds who said what to any transcript". No license mentioned.
- full_name: fixture-hal/scribe, stargazers_count: 4100, pushed_at: 2026-12-18, archived: false, license.spdx_id: Apache-2.0, description: Transcription in Python
  README: transcribes recordings, states that it has no speaker labels. Key line: "Accurate offline transcription in Python".
