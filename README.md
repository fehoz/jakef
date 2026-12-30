# cafuc

This repository holds cafuc, a dependency-free TypeScript helper that makes schema scan on JSON documents predictable.

cafuc: compact json utility for schema scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cafuc input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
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

## Why

The tool exists because integers above 2^53 lose precision when parsed as IEEE-754 doubles. A related trap is that deeply nested arrays can exhaust a recursive parser's stack.

## Edge cases it handles

- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Key order is not significant, so canonical output needs an explicit sort.

## FAQ

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
cafuc: document 1: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
cafuc: document 2: warn - deeply nested arrays can exhaust a recursive parser's stack
cafuc: document 3: ok - NaN and Infinity are not valid JSON even though JavaScript c
cafuc: document 4: warn - duplicate object keys are legal per RFC 8259 but most parser
cafuc: document 5: ok - key order is not significant, so canonical output needs an e
cafuc: document 6: fix - a UTF-8 byte order mark before the first brace breaks many s
cafuc: document 7: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
cafuc: document 8: fix - deeply nested arrays can exhaust a recursive parser's stack
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
