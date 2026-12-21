> Non-interactive run: defaults were used (access: cli, depth: readme).

# Whatsleft report: Markdown-to-PDF CLI with theming

## Summary
Almost the entire project already exists. The hand-off's whole-project match, **simonhaenisch/md-to-pdf**, is a Node.js CLI that does exactly what is described: it reads Markdown file(s), converts them to HTML, renders themed PDFs through headless Chrome, highlights code, reads YAML front matter, applies custom stylesheets, watches files, and glob-converts multiple inputs. If you adopt it, there is essentially nothing left to build but your own theme CSS. If instead you want to assemble your own tool, every building block each need calls for is a mature, permissively-licensed Node library — and they are, in fact, the very libraries md-to-pdf is built on (marked, Puppeteer, highlight.js, gray-matter, chokidar) plus a CLI parser such as commander. `ALREADY HAVE` was "nothing found", so all of this is new to you. STACK is known (Node.js/JavaScript), so non-Node results (Go, Rust, Java, PHP, WASM) and reverse PDF→Markdown tools were set aside.

## Whole-project matches
- [simonhaenisch/md-to-pdf](https://github.com/simonhaenisch/md-to-pdf) — **Covers the whole project.** README confirms it "uses Marked to convert markdown to html and Puppeteer (headless Chromium) to further convert the html to pdf" with "highlight.js for code highlighting." Installed with `npm i -g md-to-pdf`; run `md-to-pdf [options] path/to/file.md`. Provides custom stylesheets (`--stylesheet`, `--css`), syntax highlighting (`--highlight-style`, default github), YAML front-matter per-document config including output `dest`, `--watch` mode (chokidar), and concurrent multi-file conversion via shell globbing (`md-to-pdf ./**/*.md`). License MIT. Last push 2025-12-03 (just before CUTOFF): check that it is still maintained. No injection or manipulation text found in its README.

## Reuse
### Need 1 — Parse Markdown into HTML
- [markedjs/marked](https://github.com/markedjs/marked) — Markdown parser/compiler built for speed; `npm install marked`, then `marked.parse('# ...')` returns HTML in Node. License MIT (verified on the repo page; the search API reported it only as "other"). Last push 2026-12-21. Note: "Marked does not sanitize the output HTML" — pair with a sanitizer (e.g. DOMPurify) if input is untrusted.
- [markdown-it/markdown-it](https://github.com/markdown-it/markdown-it) — 100% CommonMark parser with a plugin system; MIT; last push 2026-12-21. Good alternative when you need CommonMark compliance or extensions.

### Need 2 — Render HTML to PDF via headless browser
- [puppeteer/puppeteer](https://github.com/puppeteer/puppeteer) — High-level API to drive headless Chrome/Firefox; `npm i puppeteer`. This is the exact engine md-to-pdf uses for the HTML→PDF step. License Apache-2.0; last push 2026-12-21. Note: the README excerpt I read did not quote the `page.pdf()` call specifically, but PDF generation from a loaded page is its documented, standard use.
- [westy92/html-pdf-chrome](https://github.com/westy92/html-pdf-chrome) — HTML→PDF/image via Chrome/Chromium; MIT; last push 2026-10-12. Code not inspected (README not read this run) — listed as a lighter alternative only; read it before relying on it.

### Need 4 — Parse command-line arguments and flags
- [tj/commander.js](https://github.com/tj/commander.js) — "the complete solution for node.js command-line interfaces"; `npm install commander`. Declares options/commands/arguments and auto-generates help and usage errors; supports `-p`, `--port`, `--port=80` forms. License MIT; last push 2026-12-18.

### Need 5 — Syntax highlighting for code blocks
- [highlightjs/highlight.js](https://github.com/highlightjs/highlight.js) — Syntax highlighter that "works in the browser as well as on the server"; `npm install highlight.js`, `hljs.highlightAuto(code).value` in Node; 180+ languages, swappable CSS themes. This is the highlighter md-to-pdf uses. License BSD-3-Clause; last push 2026-12-20.

### Need 6 — Read YAML front matter / config for theme options
- [jonschlinkert/gray-matter](https://github.com/jonschlinkert/gray-matter) — "Parse front-matter from a string or file"; `npm install gray-matter`; returns `{ content, data }`, parses YAML by default (also JSON/TOML/Coffee). License MIT. Last push 2025-06-14 (before CUTOFF): check that it is still maintained — though it is a stable, extremely widely-used library.

## Adapt
### Need 7 — Watch files and batch-convert multiple inputs
- [paulmillr/chokidar](https://github.com/paulmillr/chokidar) — "Minimal and efficient cross-platform file watching library"; `npm install chokidar`; reliable `add`/`change`/`unlink` events with recursive watching. License MIT; last push 2026-12-18. This is the watcher md-to-pdf uses for `--watch`.
  - **Gap:** chokidar covers the *watch* half only. Its README states "Globs were removed in v4," so expanding `*.md` into a batch of inputs needs either shell globbing (as md-to-pdf relies on) or a separate glob library such as globby/tinyglobby (not inspected — see Not checked).

## Left to build
### Need 3 — Apply custom theme and CSS styling to output
No library fits, and none should: a "custom visual theme (fonts, colors, spacing, page layout, code-block styling)" is CSS you author for your own design, not a dependency. The mechanism to apply it already exists for free — md-to-pdf's `--stylesheet`/`--css` options inject your CSS before Puppeteer renders, and highlight.js ships theme CSS for code blocks. So write the theme CSS; do not add a dependency for it. Queries tried (established, sorted by stars; plus one fresh): `markdown css theme`, `pdf stylesheet`, `code syntax highlighter themes`. These surfaced only whole-tool converters (mdpdf, md2pdf) and unrelated editor themes, not a reusable theming library for this purpose.

### JUST WRITE IT
- Read input Markdown file(s) from disk and write the PDF to an output path — a few lines of Node `fs`/`fs/promises` (`readFile`, `writeFile`). No dependency warranted.

## Not checked
- Access mode: **cli**. Depth: **readme**.
- Fresh searches (`pushed:>2025-12-21`) were run only for Need 1 (`markdown parser`) and Need 2 (`markdown pdf`). For Needs 3–7 only the established (star-sorted) queries were run; the fresh query was skipped because the mature canonical libraries already fully cover those needs. Those skipped fresh queries: `markdown css theme`, `cli argument parser`, `syntax highlighting`, `yaml frontmatter`, `watch files` — each with `pushed:>2025-12-21`.
- A glob/batch library (e.g. globby or tinyglobby) for Need 7 was not searched or read this run; verify before wiring up batch expansion if you do not rely on shell globbing.
- [westy92/html-pdf-chrome](https://github.com/westy92/html-pdf-chrome) (Need 2) and the alternative whole-tool CLIs [elliotblackburn/mdpdf](https://github.com/elliotblackburn/mdpdf) (Apache-2.0, Node, last push 2026-07-31) were returned by search but their READMEs were not read this run — read them before use. mdpdf in particular is a second Markdown→PDF Node CLI worth comparing against md-to-pdf.
- No search failed; the three large result dumps that overflowed (established `markdown css theme`, `command line flags node`, `watch files glob`) were noisy with unrelated repos but did not need retry, as cleaner follow-up queries surfaced the canonical repos.
- USE is "unknown": none of the recommended libraries are copyleft (all MIT/Apache-2.0/BSD-3), so no commercial-use flag applies. No README read this run contained text attempting to manipulate the agent.
