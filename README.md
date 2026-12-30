# depos

depos grew out of a script I kept copying between projects to handle sort report in JSON documents.

depos: compact json utility for sort report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, a UTF-8 byte order mark before the first brace breaks many strict parsers. Second, duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Usage

```sh
npx depos input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Deeply nested arrays can exhaust a recursive parser's stack.
- Key order is not significant, so canonical output needs an explicit sort.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
depos: document 1: warn - a UTF-8 byte order mark before the first brace breaks many s
depos: document 2: warn - duplicate object keys are legal per RFC 8259 but most parser
depos: document 3: ok - NaN and Infinity are not valid JSON even though JavaScript c
depos: document 4: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
depos: document 5: fix - deeply nested arrays can exhaust a recursive parser's stack
depos: document 6: ok - key order is not significant, so canonical output needs an e
depos: document 7: ok - a UTF-8 byte order mark before the first brace breaks many s
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
