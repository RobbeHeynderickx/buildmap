---
type: regex
pattern: '^## Reuse[\s\S]*?\]\(https://github\.com/([\w.-]+/[\w.-]+)[)/#](?=[\s\S]*^## Left to build)(?![\s\S]*READMEs read:[^\n]*[^\w./-]\1(?![\w-]))'
flags: im
match: not_contains
---
