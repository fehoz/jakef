# hegoz

hegoz checks environment files for path guard problems and prints a short, stable report you can diff in CI.

hegoz: compact env utility for path guard (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because .env files have no single standard for quoting or escaping. A related trap is that export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hegoz input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

.env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones.

## Example report

```
hegoz: variable 1: fix - .env files have no single standard for quoting or escaping
hegoz: variable 2: fix - export prefixes are accepted by some loaders and not others
hegoz: variable 3: fix - variable expansion like ${VAR} is loader-specific
hegoz: variable 4: ok - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

hegoz only handles path guard for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
