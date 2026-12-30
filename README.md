# cotuz

This repository holds cotuz, a dependency-free TypeScript helper that makes port scan on environment files predictable.

cotuz: compact env utility for port scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: variable expansion like ${VAR} is loader-specific, and .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cotuz input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Duplicate keys silently override earlier ones.
- Secrets end up in .env files that get committed.
- Multi-line values need quotes and are often mishandled.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled.

## Example report

```
cotuz: variable 1: warn - variable expansion like ${VAR} is loader-specific
cotuz: variable 2: fix - .env files have no single standard for quoting or escaping
cotuz: variable 3: ok - export prefixes are accepted by some loaders and not others
cotuz: variable 4: fix - duplicate keys silently override earlier ones
cotuz: variable 5: ok - secrets end up in .env files that get committed
cotuz: variable 6: fix - multi-line values need quotes and are often mishandled
cotuz: variable 7: fix - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
