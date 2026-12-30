# pacoq

This repository holds pacoq, a dependency-free TypeScript helper that makes callout report on Markdown files predictable.

pacoq: compact md utility for callout report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: fenced code blocks can use backticks or tildes, and the fence length matters, and setext headings (underlined with === or ---) are easy to miss with a regex.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx pacoq input.md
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
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Trailing double spaces create hard line breaks that editors often strip.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- HTML blocks inside Markdown switch the parser into a different mode.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode.

## Example report

```
pacoq: file 1: warn - fenced code blocks can use backticks or tildes, and the fenc
pacoq: file 2: fix - setext headings (underlined with === or ---) are easy to mis
pacoq: file 3: fix - trailing double spaces create hard line breaks that editors 
pacoq: file 4: ok - heading anchors differ between renderers when titles contain
pacoq: file 5: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
pacoq: file 6: ok - HTML blocks inside Markdown switch the parser into a differe
pacoq: file 7: fix - fenced code blocks can use backticks or tildes, and the fenc
pacoq: file 8: fix - setext headings (underlined with === or ---) are easy to mis
pacoq: file 9: fix - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
