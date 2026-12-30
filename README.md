# wofiw

wofiw checks environment files for unused fix problems and prints a short, stable report you can diff in CI.

wofiw: compact env utility for unused fix (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wofiw input.env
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
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: variable expansion like ${VAR} is loader-specific, and secrets end up in .env files that get committed.

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Multi-line values need quotes and are often mishandled.
- Export prefixes are accepted by some loaders and not others.
- Duplicate keys silently override earlier ones.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones.

## Example report

```
wofiw: variable 1: ok - variable expansion like ${VAR} is loader-specific
wofiw: variable 2: fix - secrets end up in .env files that get committed
wofiw: variable 3: warn - .env files have no single standard for quoting or escaping
wofiw: variable 4: fix - multi-line values need quotes and are often mishandled
wofiw: variable 5: ok - export prefixes are accepted by some loaders and not others
wofiw: variable 6: fix - duplicate keys silently override earlier ones
wofiw: variable 7: warn - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
