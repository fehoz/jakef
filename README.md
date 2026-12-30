# renog

renog checks Markdown files for heading map problems and prints a short, stable report you can diff in CI.

renog: compact md utility for heading map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: HTML blocks inside Markdown switch the parser into a different mode, and setext headings (underlined with === or ---) are easy to miss with a regex.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx renog input.md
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
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N files |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Trailing double spaces create hard line breaks that editors often strip.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
renog: file 1: ok - HTML blocks inside Markdown switch the parser into a differe
renog: file 2: fix - setext headings (underlined with === or ---) are easy to mis
renog: file 3: warn - heading anchors differ between renderers when titles contain
renog: file 4: fix - fenced code blocks can use backticks or tildes, and the fenc
renog: file 5: fix - trailing double spaces create hard line breaks that editors 
renog: file 6: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
renog: file 7: ok - HTML blocks inside Markdown switch the parser into a differe
renog: file 8: warn - setext headings (underlined with === or ---) are easy to mis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
