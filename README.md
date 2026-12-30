# tenux

This repository holds tenux, a dependency-free TypeScript helper that makes html fix on Markdown files predictable.

tenux: compact md utility for html fix (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx tenux input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: HTML blocks inside Markdown switch the parser into a different mode, and setext headings (underlined with === or ---) are easy to miss with a regex.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Trailing double spaces create hard line breaks that editors often strip.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
tenux: file 1: warn - HTML blocks inside Markdown switch the parser into a differe
tenux: file 2: fix - setext headings (underlined with === or ---) are easy to mis
tenux: file 3: warn - fenced code blocks can use backticks or tildes, and the fenc
tenux: file 4: fix - trailing double spaces create hard line breaks that editors 
tenux: file 5: fix - heading anchors differ between renderers when titles contain
tenux: file 6: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
tenux: file 7: ok - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
