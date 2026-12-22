---
description: When the skill's last step moves an unread repo out of Reuse or Adapt, the table row follows. Needs no network - the README cannot be read on purpose.
tags: [summary-table, no-network]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Skill]
disallowed_tools: [WebFetch, Agent]
---

Load the buildmap:buildmap skill, but skip steps 1 to 6: this is an offline test
with made-up repos and the agent already returned the report below. Do only
part 1 of step 7, the comparison with the READMEs read. There is no network, so
no README can be read. Save nothing. Print the whole corrected report and
nothing else.

# Buildmap report: Receipts to spreadsheet

## Summary
Two of the three needs are covered by existing libraries.

| Need | Verdict | Best repo |
|---|---|---|
| 1. read the text from a photo | Use as-is | [example-org/photo-text](https://github.com/example-org/photo-text) |
| 2. write expenses to a spreadsheet | Use as-is | [example-org/sheet-writer](https://github.com/example-org/sheet-writer) |
| 3. apply the household's own category rules | Build | none |

## Whole-project matches
None

## Reuse

**Need 1: read the text from a photo**
- [example-org/photo-text](https://github.com/example-org/photo-text): reads text from photos in one call. Install with pip. License: MIT. Last push: 2026-12-01. Quote: "Read text from any photo with one function call"
- [example-org/scan-reader](https://github.com/example-org/scan-reader): the same but slower. Install with pip. License: MIT. Last push: 2026-11-10. Quote: "A small OCR library for scanned pages"

**Need 2: write expenses to a spreadsheet**
- [example-org/sheet-writer](https://github.com/example-org/sheet-writer): writes xlsx files. Install with pip. License: MIT. Last push: 2026-10-05. Quote: "Write xlsx files without a spreadsheet program"

## Adapt
None

## Left to build

**Need 3: apply the household's own category rules**
Nothing fits. Queries tried: expense categories (established), household category rules (established and fresh).

## Not checked
- Access mode: no-login. Depth: readme.
- READMEs read: example-org/scan-reader
- No search failed or was skipped.
