# koxat

koxat grew out of a script I kept copying between projects to handle heading lint in Markdown files.

koxat: compact md utility for heading lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, heading anchors differ between renderers when titles contain punctuation or emoji. Second, HTML blocks inside Markdown switch the parser into a different mode.

## Usage

```sh
npx koxat input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Heading anchors differ between renderers when titles contain punctuation or emoji. HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
koxat: file 1: ok - heading anchors differ between renderers when titles contain
koxat: file 2: fix - HTML blocks inside Markdown switch the parser into a differe
koxat: file 3: warn - fenced code blocks can use backticks or tildes, and the fenc
koxat: file 4: fix - setext headings (underlined with === or ---) are easy to mis
koxat: file 5: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
koxat: file 6: warn - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
