# bemog

This repository holds bemog, a dependency-free TypeScript helper that makes anchor diff on Markdown files predictable.

bemog: compact md utility for anchor diff (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx bemog input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases, and setext headings (underlined with === or ---) are easy to miss with a regex.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Trailing double spaces create hard line breaks that editors often strip.
- HTML blocks inside Markdown switch the parser into a different mode.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N files |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report

```
bemog: file 1: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
bemog: file 2: fix - setext headings (underlined with === or ---) are easy to mis
bemog: file 3: fix - heading anchors differ between renderers when titles contain
bemog: file 4: fix - trailing double spaces create hard line breaks that editors 
bemog: file 5: fix - HTML blocks inside Markdown switch the parser into a differe
bemog: file 6: warn - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
