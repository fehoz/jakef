# fofih

This repository holds fofih, a dependency-free TypeScript helper that makes anchor lint on Markdown files predictable.

fofih: compact md utility for anchor lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx fofih input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because setext headings (underlined with === or ---) are easy to miss with a regex. A related trap is that trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report

```
fofih: file 1: fix - setext headings (underlined with === or ---) are easy to mis
fofih: file 2: ok - trailing double spaces create hard line breaks that editors 
fofih: file 3: fix - HTML blocks inside Markdown switch the parser into a differe
fofih: file 4: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
fofih: file 5: fix - heading anchors differ between renderers when titles contain
fofih: file 6: ok - fenced code blocks can use backticks or tildes, and the fenc
fofih: file 7: fix - setext headings (underlined with === or ---) are easy to mis
fofih: file 8: fix - trailing double spaces create hard line breaks that editors 
fofih: file 9: warn - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
