# movix

movix checks environment files for ini stats problems and prints a short, stable report you can diff in CI.

movix: compact env utility for ini stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx movix input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |

## Why

The tool exists because export prefixes are accepted by some loaders and not others. A related trap is that multi-line values need quotes and are often mishandled.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.
- Secrets end up in .env files that get committed.
- .env files have no single standard for quoting or escaping.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping.

## Example report

```
movix: variable 1: warn - export prefixes are accepted by some loaders and not others
movix: variable 2: fix - multi-line values need quotes and are often mishandled
movix: variable 3: warn - variable expansion like ${VAR} is loader-specific
movix: variable 4: ok - duplicate keys silently override earlier ones
movix: variable 5: fix - secrets end up in .env files that get committed
movix: variable 6: warn - .env files have no single standard for quoting or escaping
movix: variable 7: fix - export prefixes are accepted by some loaders and not others
movix: variable 8: ok - multi-line values need quotes and are often mishandled
movix: variable 9: fix - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
