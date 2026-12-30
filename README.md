# pivod

pivod checks Markdown files for table watch problems and prints a short, stable report you can diff in CI.

pivod: compact md utility for table watch (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because HTML blocks inside Markdown switch the parser into a different mode. A related trap is that CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Usage

```sh
npx pivod input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Trailing double spaces create hard line breaks that editors often strip.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report

```
pivod: file 1: warn - HTML blocks inside Markdown switch the parser into a differe
pivod: file 2: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
pivod: file 3: ok - setext headings (underlined with === or ---) are easy to mis
pivod: file 4: warn - trailing double spaces create hard line breaks that editors 
pivod: file 5: ok - heading anchors differ between renderers when titles contain
pivod: file 6: ok - fenced code blocks can use backticks or tildes, and the fenc
pivod: file 7: fix - HTML blocks inside Markdown switch the parser into a differe
pivod: file 8: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
