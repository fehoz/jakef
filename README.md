# ritig

ritig grew out of a script I kept copying between projects to handle schema lint in JSON documents.

ritig: compact json utility for schema lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, NaN and Infinity are not valid JSON even though JavaScript can print them. Second, integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Usage

```sh
npx ritig input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Deeply nested arrays can exhaust a recursive parser's stack.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Key order is not significant, so canonical output needs an explicit sort.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N documents |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Example report

```
ritig: document 1: ok - NaN and Infinity are not valid JSON even though JavaScript c
ritig: document 2: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
ritig: document 3: ok - deeply nested arrays can exhaust a recursive parser's stack
ritig: document 4: fix - a UTF-8 byte order mark before the first brace breaks many s
ritig: document 5: warn - key order is not significant, so canonical output needs an e
ritig: document 6: fix - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
