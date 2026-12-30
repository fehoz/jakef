# guzab

guzab is a small TypeScript tool for float guard on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

guzab: compact json utility for float guard (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Second, a UTF-8 byte order mark before the first brace breaks many strict parsers.

## Usage

```sh
npx guzab input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Deeply nested arrays can exhaust a recursive parser's stack.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A UTF-8 byte order mark before the first brace breaks many strict parsers. NaN and Infinity are not valid JSON even though JavaScript can print them. Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
guzab: document 1: fix - duplicate object keys are legal per RFC 8259 but most parser
guzab: document 2: ok - a UTF-8 byte order mark before the first brace breaks many s
guzab: document 3: fix - NaN and Infinity are not valid JSON even though JavaScript c
guzab: document 4: ok - deeply nested arrays can exhaust a recursive parser's stack
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

guzab only handles float guard for JSON documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
