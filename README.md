# qofek

This repository holds qofek, a dependency-free TypeScript helper that makes heading trace on Markdown files predictable.

qofek: compact md utility for heading trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx qofek input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: trailing double spaces create hard line breaks that editors often strip, and HTML blocks inside Markdown switch the parser into a different mode.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Setext headings (underlined with === or ---) are easy to miss with a regex.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N files |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
qofek: file 1: fix - trailing double spaces create hard line breaks that editors 
qofek: file 2: fix - HTML blocks inside Markdown switch the parser into a differe
qofek: file 3: fix - heading anchors differ between renderers when titles contain
qofek: file 4: warn - fenced code blocks can use backticks or tildes, and the fenc
qofek: file 5: fix - setext headings (underlined with === or ---) are easy to mis
qofek: file 6: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
qofek: file 7: ok - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
