# sigul

sigul is a small TypeScript tool for list fix on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

sigul: compact md utility for list fix (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx sigul input.md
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
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Second, fenced code blocks can use backticks or tildes, and the fence length matters.

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Trailing double spaces create hard line breaks that editors often strip.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters. HTML blocks inside Markdown switch the parser into a different mode. Trailing double spaces create hard line breaks that editors often strip. Setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
sigul: file 1: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
sigul: file 2: warn - fenced code blocks can use backticks or tildes, and the fenc
sigul: file 3: fix - HTML blocks inside Markdown switch the parser into a differe
sigul: file 4: fix - trailing double spaces create hard line breaks that editors 
sigul: file 5: ok - setext headings (underlined with === or ---) are easy to mis
sigul: file 6: fix - heading anchors differ between renderers when titles contain
sigul: file 7: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
sigul: file 8: fix - fenced code blocks can use backticks or tildes, and the fenc
sigul: file 9: fix - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
