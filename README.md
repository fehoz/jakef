# kiteb

kiteb is a small TypeScript tool for array lint on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

kiteb: compact json utility for array lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, a UTF-8 byte order mark before the first brace breaks many strict parsers. Second, key order is not significant, so canonical output needs an explicit sort.

## Usage

```sh
npx kiteb input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Deeply nested arrays can exhaust a recursive parser's stack.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. NaN and Infinity are not valid JSON even though JavaScript can print them. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
kiteb: document 1: ok - a UTF-8 byte order mark before the first brace breaks many s
kiteb: document 2: fix - key order is not significant, so canonical output needs an e
kiteb: document 3: ok - duplicate object keys are legal per RFC 8259 but most parser
kiteb: document 4: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
kiteb: document 5: ok - NaN and Infinity are not valid JSON even though JavaScript c
kiteb: document 6: fix - deeply nested arrays can exhaust a recursive parser's stack
kiteb: document 7: ok - a UTF-8 byte order mark before the first brace breaks many s
kiteb: document 8: ok - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
