# getuv

This repository holds getuv, a dependency-free TypeScript helper that makes bigint scan on JSON documents predictable.

getuv: compact json utility for bigint scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx getuv input.json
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N documents |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, NaN and Infinity are not valid JSON even though JavaScript can print them. Second, a UTF-8 byte order mark before the first brace breaks many strict parsers.

## Edge cases it handles

- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Deeply nested arrays can exhaust a recursive parser's stack.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Key order is not significant, so canonical output needs an explicit sort.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
getuv: document 1: warn - NaN and Infinity are not valid JSON even though JavaScript c
getuv: document 2: warn - a UTF-8 byte order mark before the first brace breaks many s
getuv: document 3: fix - duplicate object keys are legal per RFC 8259 but most parser
getuv: document 4: ok - deeply nested arrays can exhaust a recursive parser's stack
getuv: document 5: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
