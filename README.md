# jolez

This repository holds jolez, a dependency-free TypeScript helper that makes link scan on Markdown files predictable.

jolez: compact md utility for link scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx jolez input.md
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
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N files |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because trailing double spaces create hard line breaks that editors often strip. A related trap is that heading anchors differ between renderers when titles contain punctuation or emoji.

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- HTML blocks inside Markdown switch the parser into a different mode.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report

```
jolez: file 1: fix - trailing double spaces create hard line breaks that editors 
jolez: file 2: fix - heading anchors differ between renderers when titles contain
jolez: file 3: fix - setext headings (underlined with === or ---) are easy to mis
jolez: file 4: warn - HTML blocks inside Markdown switch the parser into a differe
jolez: file 5: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
jolez: file 6: ok - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
