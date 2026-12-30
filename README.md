# saboj

saboj is a small TypeScript tool for comment watch on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

saboj: compact json utility for comment watch (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because key order is not significant, so canonical output needs an explicit sort. A related trap is that NaN and Infinity are not valid JSON even though JavaScript can print them.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx saboj input.json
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
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. A UTF-8 byte order mark before the first brace breaks many strict parsers. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
saboj: document 1: warn - key order is not significant, so canonical output needs an e
saboj: document 2: warn - NaN and Infinity are not valid JSON even though JavaScript c
saboj: document 3: warn - a UTF-8 byte order mark before the first brace breaks many s
saboj: document 4: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
saboj: document 5: ok - duplicate object keys are legal per RFC 8259 but most parser
saboj: document 6: ok - deeply nested arrays can exhaust a recursive parser's stack
saboj: document 7: fix - key order is not significant, so canonical output needs an e
saboj: document 8: fix - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
