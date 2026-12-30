# loxuv

loxuv is a small TypeScript tool for footnote fix on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

loxuv: compact md utility for footnote fix (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, trailing double spaces create hard line breaks that editors often strip. Second, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Usage

```sh
npx loxuv input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
loxuv: file 1: fix - trailing double spaces create hard line breaks that editors 
loxuv: file 2: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
loxuv: file 3: fix - HTML blocks inside Markdown switch the parser into a differe
loxuv: file 4: ok - heading anchors differ between renderers when titles contain
loxuv: file 5: fix - fenced code blocks can use backticks or tildes, and the fenc
loxuv: file 6: ok - setext headings (underlined with === or ---) are easy to mis
loxuv: file 7: ok - trailing double spaces create hard line breaks that editors 
loxuv: file 8: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
