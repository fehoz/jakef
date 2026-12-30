# wezir

This repository holds wezir, a dependency-free TypeScript helper that makes null sort on JSON documents predictable.

wezir: compact json utility for null sort (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wezir input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because NaN and Infinity are not valid JSON even though JavaScript can print them. A related trap is that integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Key order is not significant, so canonical output needs an explicit sort.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
wezir: document 1: fix - NaN and Infinity are not valid JSON even though JavaScript c
wezir: document 2: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
wezir: document 3: warn - a UTF-8 byte order mark before the first brace breaks many s
wezir: document 4: warn - key order is not significant, so canonical output needs an e
wezir: document 5: warn - duplicate object keys are legal per RFC 8259 but most parser
wezir: document 6: warn - deeply nested arrays can exhaust a recursive parser's stack
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
