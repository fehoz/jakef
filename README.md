# diqic

diqic checks Markdown files for heading summary problems and prints a short, stable report you can diff in CI.

diqic: compact md utility for heading summary (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, fenced code blocks can use backticks or tildes, and the fence length matters. Second, setext headings (underlined with === or ---) are easy to miss with a regex.

## Usage

```sh
npx diqic input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- HTML blocks inside Markdown switch the parser into a different mode.
- Trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
diqic: file 1: ok - fenced code blocks can use backticks or tildes, and the fenc
diqic: file 2: warn - setext headings (underlined with === or ---) are easy to mis
diqic: file 3: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
diqic: file 4: ok - HTML blocks inside Markdown switch the parser into a differe
diqic: file 5: warn - trailing double spaces create hard line breaks that editors 
diqic: file 6: fix - heading anchors differ between renderers when titles contain
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
