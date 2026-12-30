# wadaz

wadaz checks JSON documents for size watch problems and prints a short, stable report you can diff in CI.

wadaz: compact json utility for size watch (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: integers above 2^53 lose precision when parsed as IEEE-754 doubles, and deeply nested arrays can exhaust a recursive parser's stack.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wadaz input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N documents |

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Key order is not significant, so canonical output needs an explicit sort.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them.

## Example report

```
wadaz: document 1: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
wadaz: document 2: fix - deeply nested arrays can exhaust a recursive parser's stack
wadaz: document 3: ok - a UTF-8 byte order mark before the first brace breaks many s
wadaz: document 4: warn - duplicate object keys are legal per RFC 8259 but most parser
wadaz: document 5: ok - key order is not significant, so canonical output needs an e
wadaz: document 6: fix - NaN and Infinity are not valid JSON even though JavaScript c
wadaz: document 7: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
