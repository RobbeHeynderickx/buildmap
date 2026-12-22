# buildmap

## What it does

Describe a project or task, and this Claude Code plugin breaks it into the
needs it has. It searches GitHub for each need, looks in the package registry of
your language where it can, adds the well-known tools that a word search misses,
and reads the best candidates on GitHub before it recommends them.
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

- copy `agents/buildmap.md` to `~/.claude/agents/`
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

## What it sends

To GitHub: generic search terms and the names of the repos it reads. To the
package registry of your project's language: generic search terms only. Nothing
else: not your project's name, not your files.

| Language | Registry |
|---|---|
| JavaScript, TypeScript | npm |
| Rust | crates.io |
| Ruby | RubyGems |
| PHP | Packagist |
| Go | pkg.go.dev |

A registry only helps to find a repo. A package without a GitHub repo is not
considered. Other languages, Python included, are searched on GitHub only: PyPI
has no open search address.

With the GitHub CLI signed in, it also searches your own repos with the same
kind of generic terms, private ones included, to find what you built before. The
README of a private repo is not read. The names of your own repos can appear in
the report on your machine, so check it before you share it. They are never used
as search terms.

## Limits

- GitHub allows 10 searches a minute without a login and 30 with the CLI.
- Without a login, GitHub allows 60 repo lookups and file-tree reads an hour.
- Code inspection reads the first repo listed for each need, not every repo.
- The report lists every README it read under "Not checked". A repo that is not
  on that list is not recommended.
- A scan takes a few minutes: 5 to 10 in our tests, longest with ten needs.
- A repo that has not been updated for a while is kept and marked, not dropped:
  many finished tools are rarely updated. The mark comes after 6 months for a
  tool tied to an outside service, API, AI model or fast-moving framework, after
  24 months for a self-contained library, and after 12 months when the type is
  unclear. Archived repos are dropped.
- A repo without a license is never recommended. If nothing else covers the need,
  the report can name it as "Reference only": read it for the approach, do not
  copy or depend on it.
- A push can be a bot or an unmerged branch. For the first repo of each need, the
  "Maintenance" line gives the latest release and whether a person really worked
  on it in the last 12 months, judged from the titles of its 10 newest commits.
- A search that is refused or fails is retried once. The search for newer tools
  is skipped when a maintained repo already fits the need. Every skipped search
  is listed in the report under "Not checked".
- Claude reads pages through a small model that can misread a detail or slightly
  reword a quote. Check the license yourself before you depend on a repo.

## Optional: the GitHub CLI and fewer prompts

With the [GitHub CLI](https://cli.github.com) installed and signed in, searches
are faster, code search is added and your own repos are checked first. Without
it, everything else still works, and the report says that your own repos were
not searched.

To avoid repeated permission prompts, allow these in your Claude Code settings:

```
WebFetch(domain:api.github.com)
WebFetch(domain:raw.githubusercontent.com)
WebFetch(domain:github.com)
```

And the registry of the language you work in:

```
WebFetch(domain:registry.npmjs.org)
WebFetch(domain:crates.io)
WebFetch(domain:rubygems.org)
WebFetch(domain:packagist.org)
WebFetch(domain:pkg.go.dev)
```

If you refuse a registry, the scan goes on with GitHub alone and the report says
so.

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

## Requirements

Claude Code. Nothing else.

## Testing

The test cases and the recall benchmark are in [evals](evals/README.md). They run with `claude plugin eval`.

## License

[MIT](LICENSE)
