# vebop

vebop is a small TypeScript tool for ref trace on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

vebop: compact json utility for ref trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, key order is not significant, so canonical output needs an explicit sort. Second, integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx vebop input.json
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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N documents |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Deeply nested arrays can exhaust a recursive parser's stack.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. NaN and Infinity are not valid JSON even though JavaScript can print them. Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
vebop: document 1: fix - key order is not significant, so canonical output needs an e
vebop: document 2: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
vebop: document 3: ok - duplicate object keys are legal per RFC 8259 but most parser
vebop: document 4: fix - NaN and Infinity are not valid JSON even though JavaScript c
vebop: document 5: fix - deeply nested arrays can exhaust a recursive parser's stack
vebop: document 6: warn - a UTF-8 byte order mark before the first brace breaks many s
vebop: document 7: fix - key order is not significant, so canonical output needs an e
vebop: document 8: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
vebop: document 9: fix - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
