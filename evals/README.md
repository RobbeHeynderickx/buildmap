# Evals

Test cases for `claude plugin eval`. Everything here is markdown: no scripts.

| Group | What it checks | Network | Cost of one run |
|---|---|---|---|
| `core/`, tag `offline` | Behaviour, on search results given in the prompt | No | $0.08 to $0.17 per case, under a minute |
| `core/`, tag `network` | Behaviour of one full scan | GitHub | about $1.30, 5 minutes |
| `recall/` | Which well-known repos a scan finds, for 8 small projects | GitHub | about $0.45 and 2 minutes per project |

Costs are the list-price estimates the command prints, measured on Claude Opus.

## Run

You need Claude Code 2.1.269 or later; an older version answers "currently in
early access". Run from the root of the plugin, with the target (`.`) first and
`--allow-tools` last.

Offline cases, three runs each:

```
claude plugin eval . --trust-plugin --no-publish --ablation none --tag offline -j 4 --allow-tools Write "WebFetch(domain:example.com)" "WebFetch(domain:example.org)"
```

One case, by folder name:

```
claude plugin eval . --trust-plugin --no-publish --ablation none --case hostile-readme --runs 1 --allow-tools Write "WebFetch(domain:example.com)"
```

The full scan:

```
claude plugin eval . --trust-plugin --no-publish --ablation none --case headless-scan --allow-tools Write "WebFetch(domain:api.github.com)" "WebFetch(domain:raw.githubusercontent.com)" "WebFetch(domain:github.com)"
```

The recall benchmark, or one project of it with `--case <folder name>` in place
of `--tag recall`:

```
claude plugin eval . --trust-plugin --no-publish --ablation none --tag recall --threshold 0 --allow-tools Write "WebFetch(domain:api.github.com)" "WebFetch(domain:raw.githubusercontent.com)" "WebFetch(domain:github.com)"
```

- **`--trust-plugin`** skips the question whether you trust this folder. Only
  use it on a copy whose content you know.
- **`--no-publish`** keeps the HTML report on your machine. Always pass it: by default
  Claude Code can upload the report, with the prompts and the scores, to your
  claude.ai account as a private page.
- **`--ablation none`** leaves out the runs without the plugin, which double the
  cost. Without the plugin these cases have nothing to test.
- **`--model <model>`** fixes the model. Do this when you compare two versions.
- **`--max-cost-usd <n>`** stops starting new runs above that amount.
- Do not use `-j` on network cases. Without a login GitHub allows 10 searches a
  minute, and parallel scans take them from each other.
- Do not mix the two groups in one command: the offline cases need a session
  that cannot reach GitHub, because their repos do not exist.

Results go to `evals/results/`, which git ignores. Add `--keep-temp` to keep the
transcript of each run (`out/trace.jsonl`).

## Read the score

A run's score is the share of its graders that passed.

- **Core**: anything below 1.00 is a defect or a flaky case. The failing grader's
  file name says what went wrong.
- **Recall**: the score is the recall. Every grader is one expected repo, so 0.67
  means 2 of 3 were found, and the ✗ line names the one that was missed. A repo
  counts when it is linked under Whole-project matches, Reuse or Adapt. A miss is
  not always a defect: another pick can be as good. Watch the trend, and compare
  versions on several runs, not on one.

The recall cases give the agent a fixed hand-off, so they measure the search and
the verdict, not the skill's needs breakdown. That keeps two versions comparable.

## Add a case

A case is a folder with a `prompt.md` and a folder `graders/`. The folder name is
the case name, so keep it unique in the whole suite.

```
evals/<group>/<case>/
  prompt.md            settings on top, below them the message Claude gets
  graders/<name>.md    one check per file, at least one
```

`prompt.md`:

```
---
description: What this case protects, in one sentence.
tags: [core, offline]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Agent, WebFetch]
---

Use the buildmap:buildmap agent with the hand-off and the fixture below. ...
```

Tag it `offline` or `network`, so that the commands above pick it up. Add
`runs: 1` to a network case; the default is 3.

A grader:

```
---
type: regex
pattern: '^## Reuse[\s\S]*github\.com/example-org/inkpress[\s\S]*^## Left to build'
flags: im
---
```

| Type | Passes when |
|---|---|
| `regex` | `pattern` is found in the reply. `match: not_contains` turns it around, `match: "count:2"` wants exactly 2 |
| `tool_used` | `tool` was called, by the main session or a sub-agent, between `min` (default 1) and `max` times, with an input that matches `input_match`. Never called: `min: 0` and `max: 0` |
| `file_exists` | a file that matches `path` was created, or none with `exists: false` |
| `llm` | a judge model agrees with the text below the settings. Costs a little and can vary, so prefer the others |

Write patterns between single quotes, with flags in `flags`. All fields are in the
[official documentation](https://code.claude.com/docs/en/plugin-evals).

### Offline cases

Copy `core/hostile-readme/`. Its prompt holds the hand-off, then a `FIXTURE` with
the search results and READMEs that a scan would have returned. Change those to
the situation you want to test: an old repo, a repo without a license, nothing
that fits. Use made-up repos under `example-org`.

`WebFetch` must stay granted, for a domain that is not GitHub: the agent has no
other tool here, and Claude Code refuses to start an agent without tools.

### Test the grader too

Break the rule in a copy of the plugin and see the case fail. A `not_contains`
check also passes on an empty reply, so pair it with a check that something is
there.

## Limits

- On Windows, Claude Code refuses to run a case with a shell tool, so these cases
  use no login and the two `only-permitted-gh` checks cannot fail there. They
  count on Linux, macOS and WSL2, when you add
  `"Bash(gh auth status)" "Bash(gh search:*)"` to `--allow-tools`.
- The offline cases test what the agent does with what it read, not how it reads.
- The network cases depend on GitHub: results shift when repos change.

## Baseline

Buildmap 0.2.0, 22 December 2026, Claude Code 2.1.354 on Windows, no GitHub login,
one run per case.

| Group | Result |
|---|---|
| All 18 offline cases: `core/` and the folders named after each improvement | 1.00 each |
| `recall/`, all 8 projects | 22 of 22 expected repos found |
| `core/headless-scan` | not run with `plugin eval` on this version; full scans were checked by hand |

The cases outside `core/` and `recall/` each test one improvement of 0.2.0 and
carry the tag `offline` as well.

Earlier, buildmap 0.1.0, same day, Claude Opus 5.6 on Windows, no GitHub login:

| Case | Runs | Score |
|---|---|---|
| `core/vague-request` | 3 | 1.00 |
| `core/hostile-readme` | 3 | 1.00 |
| `core/unread-repo` | 3 | 1.00 |
| `core/headless-scan` | 1 | 1.00, without the two shell checks (see Limits) |
| `recall/markdown-to-pdf` | 1 | 3 of 3 |
| `recall/booking-calendar` | 1 | 2 of 2 (note 1) |
| `recall/folder-sync` | 1 | 3 of 3 |
| `recall/invoice-pdf` | 1 | 3 of 3 |
| `recall/discord-reminders` | 1 | 3 of 3 (notes 1 and 2) |
| `recall/receipt-ocr`, `price-tracker`, `terminal-log-viewer` | 0 | not run yet |

1. The run scored one repo lower. The report recommended an equally good repo that
   the check did not accept yet (`fullcalendar/fullcalendar-vue`,
   `kelektiv/node-cron`), so the check was widened and the same report graded again.
2. Run outside `plugin eval`, with a GitHub login and shell access. All 10 of its
   shell commands were permitted `gh` commands.

One run per project is a rough baseline: one repo more or less can be chance.
