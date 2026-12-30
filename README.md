# zupuh

This repository holds zupuh, a dependency-free TypeScript helper that makes code report on Markdown files predictable.

zupuh: compact md utility for code report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because fenced code blocks can use backticks or tildes, and the fence length matters. A related trap is that HTML blocks inside Markdown switch the parser into a different mode.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx zupuh input.md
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
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
zupuh: file 1: fix - fenced code blocks can use backticks or tildes, and the fenc
zupuh: file 2: ok - HTML blocks inside Markdown switch the parser into a differe
zupuh: file 3: ok - heading anchors differ between renderers when titles contain
zupuh: file 4: ok - setext headings (underlined with === or ---) are easy to mis
zupuh: file 5: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
zupuh: file 6: fix - trailing double spaces create hard line breaks that editors 
zupuh: file 7: warn - fenced code blocks can use backticks or tildes, and the fenc
zupuh: file 8: ok - HTML blocks inside Markdown switch the parser into a differe
zupuh: file 9: warn - heading anchors differ between renderers when titles contain
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
