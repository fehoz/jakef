# mavom

mavom checks Markdown files for line count problems and prints a short, stable report you can diff in CI.

mavom: compact md utility for line count (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx mavom input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N files |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: setext headings (underlined with === or ---) are easy to miss with a regex, and fenced code blocks can use backticks or tildes, and the fence length matters.

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- HTML blocks inside Markdown switch the parser into a different mode.
- Trailing double spaces create hard line breaks that editors often strip.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Heading anchors differ between renderers when titles contain punctuation or emoji. HTML blocks inside Markdown switch the parser into a different mode. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
mavom: file 1: ok - setext headings (underlined with === or ---) are easy to mis
mavom: file 2: warn - fenced code blocks can use backticks or tildes, and the fenc
mavom: file 3: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
mavom: file 4: warn - heading anchors differ between renderers when titles contain
mavom: file 5: ok - HTML blocks inside Markdown switch the parser into a differe
mavom: file 6: ok - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
