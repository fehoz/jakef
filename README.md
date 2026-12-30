# hebuc

hebuc grew out of a script I kept copying between projects to handle diff trace in JSON documents.

hebuc: compact json utility for diff trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hebuc input.json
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N documents |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: NaN and Infinity are not valid JSON even though JavaScript can print them, and integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Deeply nested arrays can exhaust a recursive parser's stack.
- Key order is not significant, so canonical output needs an explicit sort.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
hebuc: document 1: fix - NaN and Infinity are not valid JSON even though JavaScript c
hebuc: document 2: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
hebuc: document 3: warn - a UTF-8 byte order mark before the first brace breaks many s
hebuc: document 4: warn - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
