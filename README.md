# fexez

This repository holds fexez, a dependency-free TypeScript helper that makes schema count on JSON documents predictable.

fexez: compact json utility for schema count (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx fexez input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because key order is not significant, so canonical output needs an explicit sort. A related trap is that a UTF-8 byte order mark before the first brace breaks many strict parsers.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Deeply nested arrays can exhaust a recursive parser's stack.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N documents |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Key order is not significant, so canonical output needs an explicit sort. A UTF-8 byte order mark before the first brace breaks many strict parsers. Deeply nested arrays can exhaust a recursive parser's stack. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
fexez: document 1: fix - key order is not significant, so canonical output needs an e
fexez: document 2: fix - a UTF-8 byte order mark before the first brace breaks many s
fexez: document 3: ok - deeply nested arrays can exhaust a recursive parser's stack
fexez: document 4: fix - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
