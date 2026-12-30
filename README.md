# veron

This repository holds veron, a dependency-free TypeScript helper that makes schema score on JSON documents predictable.

veron: compact json utility for schema score (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx veron input.json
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
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because key order is not significant, so canonical output needs an explicit sort. A related trap is that integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Deeply nested arrays can exhaust a recursive parser's stack.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## FAQ

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Example report

```
veron: document 1: warn - key order is not significant, so canonical output needs an e
veron: document 2: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
veron: document 3: warn - a UTF-8 byte order mark before the first brace breaks many s
veron: document 4: ok - deeply nested arrays can exhaust a recursive parser's stack
veron: document 5: fix - NaN and Infinity are not valid JSON even though JavaScript c
veron: document 6: fix - duplicate object keys are legal per RFC 8259 but most parser
veron: document 7: fix - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
