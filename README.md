# kigug

This repository holds kigug, a dependency-free TypeScript helper that makes list summary on Markdown files predictable.

kigug: compact md utility for list summary (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: setext headings (underlined with === or ---) are easy to miss with a regex, and fenced code blocks can use backticks or tildes, and the fence length matters.

## Usage

```sh
npx kigug input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N files |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
kigug: file 1: warn - setext headings (underlined with === or ---) are easy to mis
kigug: file 2: ok - fenced code blocks can use backticks or tildes, and the fenc
kigug: file 3: warn - heading anchors differ between renderers when titles contain
kigug: file 4: ok - trailing double spaces create hard line breaks that editors 
kigug: file 5: fix - HTML blocks inside Markdown switch the parser into a differe
kigug: file 6: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
kigug: file 7: warn - setext headings (underlined with === or ---) are easy to mis
kigug: file 8: fix - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
