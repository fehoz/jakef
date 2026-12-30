# mosab

This repository holds mosab, a dependency-free TypeScript helper that makes dup stats on environment files predictable.

mosab: compact env utility for dup stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx mosab input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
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
- Secrets end up in .env files that get committed.
- Duplicate keys silently override earlier ones.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping.

## Example report

```
mosab: variable 1: fix - variable expansion like ${VAR} is loader-specific
mosab: variable 2: warn - multi-line values need quotes and are often mishandled
mosab: variable 3: ok - export prefixes are accepted by some loaders and not others
mosab: variable 4: warn - secrets end up in .env files that get committed
mosab: variable 5: ok - duplicate keys silently override earlier ones
mosab: variable 6: fix - .env files have no single standard for quoting or escaping
mosab: variable 7: warn - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
