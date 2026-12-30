# benih

This repository holds benih, a dependency-free TypeScript helper that makes ndjson score on JSON documents predictable.

benih: compact json utility for ndjson score (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx benih input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because key order is not significant, so canonical output needs an explicit sort. A related trap is that NaN and Infinity are not valid JSON even though JavaScript can print them.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Deeply nested arrays can exhaust a recursive parser's stack.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N documents |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
benih: document 1: ok - key order is not significant, so canonical output needs an e
benih: document 2: warn - NaN and Infinity are not valid JSON even though JavaScript c
benih: document 3: ok - deeply nested arrays can exhaust a recursive parser's stack
benih: document 4: ok - a UTF-8 byte order mark before the first brace breaks many s
benih: document 5: ok - duplicate object keys are legal per RFC 8259 but most parser
benih: document 6: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
benih: document 7: ok - key order is not significant, so canonical output needs an e
benih: document 8: warn - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
