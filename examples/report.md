> Non-interactive run: defaults were used (access: no-login, depth: readme). The GitHub CLI was not available (not permitted in this session), so no-login was used.

# Whatsleft report: Markdown-to-PDF themed CLI

## Summary
Most of this project already exists, in two senses. First, the hand-off itself names a whole-project match (`solworktech/md2pdf`) that does nearly everything described: Markdown-to-PDF CLI with syntax highlighting, selectable/custom themes, TOC autogeneration and pagination. Second, the individual building blocks are mature and reusable: Markdown parsing (micromark), code highlighting (starry-night), and HTML/CSS-to-PDF with page breaks, headers and footers (takumi, html2pdf) are all actively maintained with clear licenses. The genuinely bespoke parts are small: the CSS theme files themselves, the CLI wiring, TOC assembly, and the file I/O — most of which fall under "just write it." Note: `ALREADY HAVE` is "nothing found," so nothing is owned yet; the whole-project match beats assembling pieces if you are willing to adopt or fork it. One caveat colors everything below: the project's implementation language was not given, so the concrete libraries I can recommend are JavaScript/TypeScript or Rust. If the project targets another language, these do not apply directly.

## Whole-project matches
From the hand-off (not re-verified by me in this run):
- `solworktech/md2pdf` — CLI generating PDFs from Markdown with syntax highlighting, dark/light/custom themes, TOC autogeneration and pagination.
- `Dicklesworthstone/franken_markdown` — Markdown renderer producing HTML, PDF and EPUB with minimal dependencies.

## Reuse

### Need 1 — Markdown parsing to HTML or AST
- [micromark/micromark](https://github.com/micromark/micromark) — "The smallest CommonMark compliant markdown parser. With positional info and concrete tokens." 100% CommonMark, GFM/MDX/frontmatter/math via extensions, safe by default. Compiles tokens directly to HTML, and the same token stream feeds `mdast-util-from-markdown` to build an AST — so it covers both the HTML path and the AST path the project needs. Install `npm install micromark` (ESM only, Node 16+). License MIT. Last push 2026-12-04.

### Need 2 — HTML to PDF rendering
- [kane50613/takumi](https://github.com/kane50613/takumi) — renders HTML and CSS to PDF without a headless browser; "handles page breaks, widows and orphans, repeating headers, footers," plus selectable subsetted text, bookmarks and tagged PDF. Install `bun i takumi-pdf` (Node/Bun). Limit: "implements a subset of browser CSS and does not run page scripts"; `blur()`/`drop-shadow()` not drawn. Good fit if the HTML is static (which is true for Markdown output). License Apache-2.0. Last push 2026-12-21.
- [ilaborie/html2pdf](https://github.com/ilaborie/html2pdf) — Rust CLI wrapping headless Chrome: `html2pdf file.html`, with `--header`/`--footer` HTML templates, paper sizes, margins, page ranges, and navigation/load/network-idle wait control. Use this if you want full browser fidelity and already accept a Chrome dependency. License Apache-2.0. Last push 2026-12-07.

### Need 5 — Code-block syntax highlighting
- [wooorm/starry-night](https://github.com/wooorm/starry-night) — "Syntax highlighting, like what GitHub uses... but free and open source and JavaScript!" 600+ TextMate grammars, emits a hast tree with GitHub-style CSS classes that serialize to HTML, with dark/light CSS-variable themes. Install `npm install @wooorm/starry-night`. Limit: heavy for browsers (~250 kB common, 1.6 MB full) — fine for a CLI. License MIT. Last push 2026-12-04.

### Need 7 — Page layout: headers, footers, page breaks
- [kane50613/takumi](https://github.com/kane50613/takumi) — same library as Need 2; it explicitly handles page breaks, widows/orphans, and repeating headers and footers through CSS paged-media, which is exactly this need. Apache-2.0, last push 2026-12-21.
- [ilaborie/html2pdf](https://github.com/ilaborie/html2pdf) — provides `--header`/`--footer` print templates and page breaks via Chrome's CSS `@page` support. Apache-2.0, last push 2026-12-07.

This need has no separate dependency: whichever HTML-to-PDF engine you pick from Need 2 supplies headers, footers and page breaks via CSS paged media. Do not add a third library for it.

## Adapt
None.

## Left to build

### Need 3 — Custom theme and CSS styling layer
Build. No reusable, drop-in theming library survived. The two theme collections found are coupled to their host tools: `byteuser1977/ColaMD-themes` is "not independently reusable" (tied to ColaMD's CSS contract and DOM classes), and `Julynx/markdown_convert_themes` has no license. The theme layer is inherently project-specific CSS. A good pattern to copy (not depend on) is in `centricle/markdown2pdf`: base styles under `@layer base` so an unlayered user stylesheet overrides without specificity fights, `@page` rules for geometry, and highlight.js-style class names for code. Queries tried: `markdown pdf theme css`, `awesome markdown`.

### Need 4 — CLI argument parsing and command structure
Build / pick per language. This is language-specific and the project's language was not given. `c4spar/cliffy` (MIT, TypeScript, Deno/Node/Bun; type-safe commands, auto help, shell completions) is a strong fit *if* the project is JS/TS. Every mainstream language has a mature equivalent; choose once the language is fixed. Do not treat this as a cross-language dependency. Queries tried: `cli framework argument parser`.

### Need 6 — Table-of-contents generation
Build. All candidates were trivial, 0-star, and several had no license (`rjrajput-web3/markdown-toc-generator`, `rapideclipse3250/md-toc-helper-uhv`); `prashant-malla/laravel-auto-toc` is Laravel-specific. TOC generation is normally a few lines over the parser's heading nodes (slugify headings, emit anchor ids, build a nested list) or a parser plugin, so a dependency is not warranted. Queries tried: `toc generator heading anchors`, `awesome markdown`.

### JUST WRITE IT
- Reading the input Markdown file and writing the output PDF file (basic file I/O).
- Mapping CLI flags to options and resolving a theme by name.

## Not checked
- Access mode: **no-login**. Depth: **readme**.
- No search failed; all queries returned valid JSON with the requested fields.
- **Project implementation language unknown.** This is the main open question — it determines whether the JavaScript (micromark, starry-night, takumi, cliffy) and Rust (html2pdf, takumi) recommendations are usable, and which CLI/TOC approach to take.
- Unread repos (searched, not opened): `Julynx/markdown_convert_themes`, `api-evangelist/docraptor` (no license), the four 0-star `markdown-toc-generator`/`md-toc-helper` repos, `DynamicDocumentApi/html-to-pdf-nodejs`, `justiceneslo-rgb/pdfkit-report`, `restorecommerce/pdf-rendering-srv`, `danomatic/react-pdf-html`, `KDE/syntax-highlighting` (license field null). None were read because stronger, licensed, read candidates already covered their needs.
- The two whole-project matches were taken from the hand-off and not independently opened in this run.
