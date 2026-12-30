# riqoh

riqoh grew out of a script I kept copying between projects to handle diff lint in JSON documents.

riqoh: compact json utility for diff lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a UTF-8 byte order mark before the first brace breaks many strict parsers, and NaN and Infinity are not valid JSON even though JavaScript can print them.

## Usage

```sh
npx riqoh input.json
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
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Deeply nested arrays can exhaust a recursive parser's stack.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N documents |

## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
riqoh: document 1: ok - a UTF-8 byte order mark before the first brace breaks many s
riqoh: document 2: ok - NaN and Infinity are not valid JSON even though JavaScript c
riqoh: document 3: ok - key order is not significant, so canonical output needs an e
riqoh: document 4: fix - duplicate object keys are legal per RFC 8259 but most parser
riqoh: document 5: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
riqoh: document 6: warn - deeply nested arrays can exhaust a recursive parser's stack
riqoh: document 7: fix - a UTF-8 byte order mark before the first brace breaks many s
riqoh: document 8: fix - NaN and Infinity are not valid JSON even though JavaScript c
riqoh: document 9: fix - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
