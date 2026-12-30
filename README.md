# jimor

jimor checks Markdown files for footnote score problems and prints a short, stable report you can diff in CI.

jimor: compact md utility for footnote score (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx jimor input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N files |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, setext headings (underlined with === or ---) are easy to miss with a regex. Second, fenced code blocks can use backticks or tildes, and the fence length matters.

## Edge cases it handles

- Trailing double spaces create hard line breaks that editors often strip.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- HTML blocks inside Markdown switch the parser into a different mode.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
jimor: file 1: ok - setext headings (underlined with === or ---) are easy to mis
jimor: file 2: fix - fenced code blocks can use backticks or tildes, and the fenc
jimor: file 3: fix - trailing double spaces create hard line breaks that editors 
jimor: file 4: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
jimor: file 5: warn - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
