# vomir

vomir is a small TypeScript tool for footnote diff on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

vomir: compact md utility for footnote diff (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx vomir input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Second, setext headings (underlined with === or ---) are easy to miss with a regex.

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
vomir: file 1: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
vomir: file 2: fix - setext headings (underlined with === or ---) are easy to mis
vomir: file 3: warn - HTML blocks inside Markdown switch the parser into a differe
vomir: file 4: warn - fenced code blocks can use backticks or tildes, and the fenc
vomir: file 5: ok - heading anchors differ between renderers when titles contain
vomir: file 6: ok - trailing double spaces create hard line breaks that editors 
vomir: file 7: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
vomir: file 8: warn - setext headings (underlined with === or ---) are easy to mis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
