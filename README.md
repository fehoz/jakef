# kuqif

kuqif checks Markdown files for excerpt sort problems and prints a short, stable report you can diff in CI.

kuqif: compact md utility for excerpt sort (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Second, trailing double spaces create hard line breaks that editors often strip.

## Usage

```sh
npx kuqif input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- HTML blocks inside Markdown switch the parser into a different mode.
- Setext headings (underlined with === or ---) are easy to miss with a regex.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Trailing double spaces create hard line breaks that editors often strip. Fenced code blocks can use backticks or tildes, and the fence length matters. HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
kuqif: file 1: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
kuqif: file 2: ok - trailing double spaces create hard line breaks that editors 
kuqif: file 3: fix - fenced code blocks can use backticks or tildes, and the fenc
kuqif: file 4: ok - HTML blocks inside Markdown switch the parser into a differe
kuqif: file 5: warn - setext headings (underlined with === or ---) are easy to mis
kuqif: file 6: ok - heading anchors differ between renderers when titles contain
kuqif: file 7: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
kuqif: file 8: ok - trailing double spaces create hard line breaks that editors 
kuqif: file 9: fix - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
