# bagiv

bagiv grew out of a script I kept copying between projects to handle line stats in Markdown files.

bagiv: compact md utility for line stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: setext headings (underlined with === or ---) are easy to miss with a regex, and trailing double spaces create hard line breaks that editors often strip.

## Usage

```sh
npx bagiv input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
- HTML blocks inside Markdown switch the parser into a different mode.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji. HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
bagiv: file 1: warn - setext headings (underlined with === or ---) are easy to mis
bagiv: file 2: fix - trailing double spaces create hard line breaks that editors 
bagiv: file 3: warn - heading anchors differ between renderers when titles contain
bagiv: file 4: fix - HTML blocks inside Markdown switch the parser into a differe
bagiv: file 5: warn - fenced code blocks can use backticks or tildes, and the fenc
bagiv: file 6: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
bagiv: file 7: ok - setext headings (underlined with === or ---) are easy to mis
bagiv: file 8: fix - trailing double spaces create hard line breaks that editors 
bagiv: file 9: ok - heading anchors differ between renderers when titles contain
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
