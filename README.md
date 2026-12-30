# nitij

nitij grew out of a script I kept copying between projects to handle ndjson scan in JSON documents.

nitij: compact json utility for ndjson scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx nitij input.json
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
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N documents |

## Why

Two details cause most bugs here. First, a UTF-8 byte order mark before the first brace breaks many strict parsers. Second, integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. NaN and Infinity are not valid JSON even though JavaScript can print them. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
nitij: document 1: warn - a UTF-8 byte order mark before the first brace breaks many s
nitij: document 2: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
nitij: document 3: warn - key order is not significant, so canonical output needs an e
nitij: document 4: ok - duplicate object keys are legal per RFC 8259 but most parser
nitij: document 5: warn - NaN and Infinity are not valid JSON even though JavaScript c
nitij: document 6: ok - deeply nested arrays can exhaust a recursive parser's stack
nitij: document 7: ok - a UTF-8 byte order mark before the first brace breaks many s
nitij: document 8: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
