# vesar

This repository holds vesar, a dependency-free TypeScript helper that makes float map on JSON documents predictable.

vesar: compact json utility for float map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because a UTF-8 byte order mark before the first brace breaks many strict parsers. A related trap is that NaN and Infinity are not valid JSON even though JavaScript can print them.

## Usage

```sh
npx vesar input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Deeply nested arrays can exhaust a recursive parser's stack.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort. Deeply nested arrays can exhaust a recursive parser's stack. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
vesar: document 1: ok - a UTF-8 byte order mark before the first brace breaks many s
vesar: document 2: ok - NaN and Infinity are not valid JSON even though JavaScript c
vesar: document 3: warn - key order is not significant, so canonical output needs an e
vesar: document 4: fix - deeply nested arrays can exhaust a recursive parser's stack
vesar: document 5: warn - duplicate object keys are legal per RFC 8259 but most parser
vesar: document 6: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
vesar: document 7: warn - a UTF-8 byte order mark before the first brace breaks many s
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
