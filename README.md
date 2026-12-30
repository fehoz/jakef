# xutax

This repository holds xutax, a dependency-free TypeScript helper that makes ndjson trace on JSON documents predictable.

xutax: compact json utility for ndjson trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, key order is not significant, so canonical output needs an explicit sort. Second, deeply nested arrays can exhaust a recursive parser's stack.

## Usage

```sh
npx xutax input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Key order is not significant, so canonical output needs an explicit sort. Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
xutax: document 1: fix - key order is not significant, so canonical output needs an e
xutax: document 2: fix - deeply nested arrays can exhaust a recursive parser's stack
xutax: document 3: ok - a UTF-8 byte order mark before the first brace breaks many s
xutax: document 4: fix - duplicate object keys are legal per RFC 8259 but most parser
xutax: document 5: ok - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

xutax only handles ndjson trace for JSON documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
