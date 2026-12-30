# marur

marur checks environment files for var sort problems and prints a short, stable report you can diff in CI.

marur: compact env utility for var sort (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx marur input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because variable expansion like ${VAR} is loader-specific. A related trap is that multi-line values need quotes and are often mishandled.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones.

## Example report

```
marur: variable 1: fix - variable expansion like ${VAR} is loader-specific
marur: variable 2: ok - multi-line values need quotes and are often mishandled
marur: variable 3: warn - export prefixes are accepted by some loaders and not others
marur: variable 4: ok - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

marur only handles var sort for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
