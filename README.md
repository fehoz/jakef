# wikev

wikev is a small TypeScript tool for unused trace on environment files: it reads input, reports what it finds, and exits with a clear status code.

wikev: compact env utility for unused trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx wikev input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, variable expansion like ${VAR} is loader-specific. Second, .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Multi-line values need quotes and are often mishandled.
- Export prefixes are accepted by some loaders and not others.
- Duplicate keys silently override earlier ones.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones.

## Example report

```
wikev: variable 1: fix - variable expansion like ${VAR} is loader-specific
wikev: variable 2: ok - .env files have no single standard for quoting or escaping
wikev: variable 3: warn - secrets end up in .env files that get committed
wikev: variable 4: warn - multi-line values need quotes and are often mishandled
wikev: variable 5: warn - export prefixes are accepted by some loaders and not others
wikev: variable 6: warn - duplicate keys silently override earlier ones
wikev: variable 7: warn - variable expansion like ${VAR} is loader-specific
wikev: variable 8: warn - .env files have no single standard for quoting or escaping
wikev: variable 9: fix - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
