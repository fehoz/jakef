# rotec

This repository holds rotec, a dependency-free TypeScript helper that makes flag guard on environment files predictable.

rotec: compact env utility for flag guard (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx rotec input.env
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
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N variables |

## Why

Two details cause most bugs here. First, variable expansion like ${VAR} is loader-specific. Second, secrets end up in .env files that get committed.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- .env files have no single standard for quoting or escaping.
- Multi-line values need quotes and are often mishandled.
- Duplicate keys silently override earlier ones.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones.

## Example report

```
rotec: variable 1: fix - variable expansion like ${VAR} is loader-specific
rotec: variable 2: fix - secrets end up in .env files that get committed
rotec: variable 3: ok - export prefixes are accepted by some loaders and not others
rotec: variable 4: ok - .env files have no single standard for quoting or escaping
rotec: variable 5: warn - multi-line values need quotes and are often mishandled
rotec: variable 6: ok - duplicate keys silently override earlier ones
rotec: variable 7: warn - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
