# camuh

camuh is a small TypeScript tool for ref stats on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

camuh: compact json utility for ref stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx camuh input.json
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
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because integers above 2^53 lose precision when parsed as IEEE-754 doubles. A related trap is that deeply nested arrays can exhaust a recursive parser's stack.

## Edge cases it handles

- NaN and Infinity are not valid JSON even though JavaScript can print them.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Key order is not significant, so canonical output needs an explicit sort.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
camuh: document 1: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
camuh: document 2: fix - deeply nested arrays can exhaust a recursive parser's stack
camuh: document 3: warn - NaN and Infinity are not valid JSON even though JavaScript c
camuh: document 4: fix - a UTF-8 byte order mark before the first brace breaks many s
camuh: document 5: ok - duplicate object keys are legal per RFC 8259 but most parser
camuh: document 6: fix - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
