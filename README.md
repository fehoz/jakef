# nugug

nugug is a small TypeScript tool for list map on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

nugug: compact md utility for list map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Second, setext headings (underlined with === or ---) are easy to miss with a regex.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx nugug input.md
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
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## FAQ

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
nugug: file 1: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
nugug: file 2: fix - setext headings (underlined with === or ---) are easy to mis
nugug: file 3: fix - HTML blocks inside Markdown switch the parser into a differe
nugug: file 4: fix - fenced code blocks can use backticks or tildes, and the fenc
nugug: file 5: fix - heading anchors differ between renderers when titles contain
nugug: file 6: warn - trailing double spaces create hard line breaks that editors 
nugug: file 7: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
