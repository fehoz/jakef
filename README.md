# deqim

deqim is a small TypeScript tool for toc lint on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

deqim: compact md utility for toc lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx deqim input.md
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
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because HTML blocks inside Markdown switch the parser into a different mode. A related trap is that setext headings (underlined with === or ---) are easy to miss with a regex.

## Edge cases it handles

- Trailing double spaces create hard line breaks that editors often strip.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip. Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
deqim: file 1: ok - HTML blocks inside Markdown switch the parser into a differe
deqim: file 2: ok - setext headings (underlined with === or ---) are easy to mis
deqim: file 3: ok - trailing double spaces create hard line breaks that editors 
deqim: file 4: warn - fenced code blocks can use backticks or tildes, and the fenc
deqim: file 5: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
deqim: file 6: ok - heading anchors differ between renderers when titles contain
deqim: file 7: warn - HTML blocks inside Markdown switch the parser into a differe
deqim: file 8: fix - setext headings (underlined with === or ---) are easy to mis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
