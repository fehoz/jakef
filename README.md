# soked

soked checks JSON documents for array report problems and prints a short, stable report you can diff in CI.

soked: compact json utility for array report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx soked input.json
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
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N documents |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: key order is not significant, so canonical output needs an explicit sort, and deeply nested arrays can exhaust a recursive parser's stack.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Key order is not significant, so canonical output needs an explicit sort. Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. NaN and Infinity are not valid JSON even though JavaScript can print them.

## Example report

```
soked: document 1: warn - key order is not significant, so canonical output needs an e
soked: document 2: fix - deeply nested arrays can exhaust a recursive parser's stack
soked: document 3: fix - a UTF-8 byte order mark before the first brace breaks many s
soked: document 4: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
soked: document 5: warn - duplicate object keys are legal per RFC 8259 but most parser
soked: document 6: warn - NaN and Infinity are not valid JSON even though JavaScript c
soked: document 7: warn - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
