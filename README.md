# ruxot

ruxot checks Markdown files for word guard problems and prints a short, stable report you can diff in CI.

ruxot: compact md utility for word guard (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, trailing double spaces create hard line breaks that editors often strip. Second, fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx ruxot input.md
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
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Setext headings (underlined with === or ---) are easy to miss with a regex.

## FAQ

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Trailing double spaces create hard line breaks that editors often strip. Fenced code blocks can use backticks or tildes, and the fence length matters. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
ruxot: file 1: fix - trailing double spaces create hard line breaks that editors 
ruxot: file 2: warn - fenced code blocks can use backticks or tildes, and the fenc
ruxot: file 3: fix - HTML blocks inside Markdown switch the parser into a differe
ruxot: file 4: warn - heading anchors differ between renderers when titles contain
ruxot: file 5: fix - setext headings (underlined with === or ---) are easy to mis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
