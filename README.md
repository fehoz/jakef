# miqat

miqat checks Markdown files for table count problems and prints a short, stable report you can diff in CI.

miqat: compact md utility for table count (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases, and trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx miqat input.md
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
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Trailing double spaces create hard line breaks that editors often strip. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report

```
miqat: file 1: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
miqat: file 2: warn - trailing double spaces create hard line breaks that editors 
miqat: file 3: fix - setext headings (underlined with === or ---) are easy to mis
miqat: file 4: ok - HTML blocks inside Markdown switch the parser into a differe
miqat: file 5: ok - heading anchors differ between renderers when titles contain
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
