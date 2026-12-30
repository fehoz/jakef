# pelus

pelus checks JSON documents for diff stats problems and prints a short, stable report you can diff in CI.

pelus: compact json utility for diff stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: NaN and Infinity are not valid JSON even though JavaScript can print them, and key order is not significant, so canonical output needs an explicit sort.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx pelus input.json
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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N documents |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Deeply nested arrays can exhaust a recursive parser's stack.

## FAQ

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
pelus: document 1: ok - NaN and Infinity are not valid JSON even though JavaScript c
pelus: document 2: ok - key order is not significant, so canonical output needs an e
pelus: document 3: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
pelus: document 4: ok - duplicate object keys are legal per RFC 8259 but most parser
pelus: document 5: warn - deeply nested arrays can exhaust a recursive parser's stack
pelus: document 6: warn - a UTF-8 byte order mark before the first brace breaks many s
pelus: document 7: warn - NaN and Infinity are not valid JSON even though JavaScript c
pelus: document 8: ok - key order is not significant, so canonical output needs an e
pelus: document 9: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
