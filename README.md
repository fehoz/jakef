# rodex

rodex is a small TypeScript tool for big scan on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

rodex: compact json utility for big scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because NaN and Infinity are not valid JSON even though JavaScript can print them. A related trap is that deeply nested arrays can exhaust a recursive parser's stack.

## Usage

```sh
npx rodex input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N documents |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
rodex: document 1: fix - NaN and Infinity are not valid JSON even though JavaScript c
rodex: document 2: ok - deeply nested arrays can exhaust a recursive parser's stack
rodex: document 3: ok - a UTF-8 byte order mark before the first brace breaks many s
rodex: document 4: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
rodex: document 5: ok - duplicate object keys are legal per RFC 8259 but most parser
rodex: document 6: fix - key order is not significant, so canonical output needs an e
rodex: document 7: warn - NaN and Infinity are not valid JSON even though JavaScript c
rodex: document 8: ok - deeply nested arrays can exhaust a recursive parser's stack
rodex: document 9: warn - a UTF-8 byte order mark before the first brace breaks many s
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
