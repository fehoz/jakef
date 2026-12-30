# laheh

laheh checks Markdown files for word audit problems and prints a short, stable report you can diff in CI.

laheh: compact md utility for word audit (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: setext headings (underlined with === or ---) are easy to miss with a regex, and heading anchors differ between renderers when titles contain punctuation or emoji.

## Usage

```sh
npx laheh input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Trailing double spaces create hard line breaks that editors often strip.
- HTML blocks inside Markdown switch the parser into a different mode.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode.

## Example report

```
laheh: file 1: ok - setext headings (underlined with === or ---) are easy to mis
laheh: file 2: ok - heading anchors differ between renderers when titles contain
laheh: file 3: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
laheh: file 4: fix - fenced code blocks can use backticks or tildes, and the fenc
laheh: file 5: warn - trailing double spaces create hard line breaks that editors 
laheh: file 6: warn - HTML blocks inside Markdown switch the parser into a differe
laheh: file 7: ok - setext headings (underlined with === or ---) are easy to mis
laheh: file 8: warn - heading anchors differ between renderers when titles contain
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
