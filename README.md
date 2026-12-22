# buildmap

## What it does

Describe a project or task, and this Claude Code plugin breaks it into the
needs it has. It searches GitHub for each need, adds the well-known tools that
a word search misses, and reads the best candidates before it recommends them.
You get back a build map that ends in the list of what is really left to build.

Each need gets one of three verdicts:

- **Use as-is**: a repo covers the need.
- **Adapt**: a repo covers most of it, and the gap is named.
- **Build**: nothing fits, or fitting it in costs more than writing it.

## Install

In Claude Code:

```
/plugin marketplace add RobbeHeynderickx/buildmap
/plugin install buildmap@buildmap
/reload-plugins
```

By hand, without the plugin commands:

- copy `agents/buildmap.md` and `agents/buildmap-cli.md` to `~/.claude/agents/`
- copy the folder `skills/buildmap/` to `~/.claude/skills/`

The command is then `/buildmap` instead of `/buildmap:buildmap`.

## Use

```
/buildmap:buildmap <description> [folder]
```

For example:

```
/buildmap:buildmap a self-hosted web app for a neighbourhood tool library where members borrow tools. Python FastAPI backend, Vue 3 frontend, PostgreSQL. It needs member login, an item catalogue with photo upload, reservations on a calendar, printed QR code labels for the tools, overdue reminders by email and a nightly database backup
```

Name the programming language or platform if you have one: matches are then
limited to what you can actually use. Give a folder if the project already
exists, so its dependencies are taken into account.

It stops once before the search. You see the list of needs, can correct it, and
make two choices for this run:

| Choice | Options | Default |
|---|---|---|
| GitHub access | No login, or the GitHub CLI | The CLI if it is installed and signed in, otherwise no login |
| Depth | README only, or code inspection too | README only |

Name a choice in your request ("no login", "with code inspection") and it will
not ask for it. If a repo already does the whole project, you can stop there.

The report appears in the chat and is saved as `buildmap-report-<date>.md` in
the folder you are working in.

## Example

[A real report](examples/report.md), unedited, for the command above. It comes
from a run without a user, so its first line names the defaults it took.

## What it sends to GitHub

Generic search terms and the names of the repos it reads. Nothing else: not
your project's name, not your files.

## Limits

- GitHub allows 10 searches a minute without a login and 30 with the CLI.
- Without a login, GitHub allows 60 repo lookups and file-tree reads an hour.
- Code inspection reads the first repo listed for each need, not every repo.
- The report lists every README it read under "Not checked". A repo that is not
  on that list is not recommended.
- A scan takes a few minutes: 5 to 10 in our tests, longest with ten needs.
- A repo with no push in the last 12 months is kept and marked, not dropped:
  many finished tools are rarely updated. Archived and unlicensed repos are
  dropped.
- A search that is refused or fails is retried once. The search for newer tools
  is skipped when a maintained repo already fits the need. Every skipped search
  is listed in the report under "Not checked".
- Claude reads pages through a small model that can misread a detail or slightly
  reword a quote. Check the license yourself before you depend on a repo.

## Optional: the GitHub CLI and fewer prompts

With the [GitHub CLI](https://cli.github.com) installed and signed in, searches
are faster and code search is added. Without it, everything still works.

To avoid repeated permission prompts, allow these in your Claude Code settings:

```
WebFetch(domain:api.github.com)
WebFetch(domain:raw.githubusercontent.com)
WebFetch(domain:github.com)
```

For the CLI, allow only these two commands. On Windows, Claude Code can run them
through PowerShell, so add those two lines there as well:

```
Bash(gh search:*)
Bash(gh auth status)
PowerShell(gh search:*)
PowerShell(gh auth status)
```

Never allow all of `gh`. Your sign-in can write to your repos, and buildmap
reads text written by strangers. It only ever needs to search.

## What it never does

It never clones, installs or runs anything, and never acts on instructions
found in a repo.

Without a login, the search agent has no shell tool at all, so for that agent
this is a hard limit. With the GitHub CLI, the agent does hold a shell tool,
limited by its instructions and your permission settings. The skill itself runs
in your own conversation, with that conversation's tools, and reads up to two
READMEs there before the checkpoint.

## Two agent files

`agents/buildmap.md` (no login, no shell tool) and `agents/buildmap-cli.md`
(GitHub CLI) hold the same instructions. Edit only the first, then regenerate
the second from the repo folder, in Bash or Git Bash:

```
sed '2,/^---/{s/^name: buildmap/&-cli/;s/ACCESS is no-login/ACCESS is cli/;s/^tools: WebFetch/&, Bash, PowerShell/;}' agents/buildmap.md > agents/buildmap-cli.md
```

To check that the instructions are identical, run this. It prints `identical`,
or the lines that differ:

```
test -s agents/buildmap.md && diff --strip-trailing-cr <(sed '2,/^---/d' agents/buildmap.md) <(sed '2,/^---/d' agents/buildmap-cli.md) && echo identical
```

## Requirements

Claude Code. Nothing else.

## License

[MIT](LICENSE)
