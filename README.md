# mijiw

This repository holds mijiw, a dependency-free TypeScript helper that makes url report on environment files predictable.

mijiw: compact env utility for url report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx mijiw input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because variable expansion like ${VAR} is loader-specific. A related trap is that export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.
- .env files have no single standard for quoting or escaping.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones.

## Example report

```
mijiw: variable 1: warn - variable expansion like ${VAR} is loader-specific
mijiw: variable 2: ok - export prefixes are accepted by some loaders and not others
mijiw: variable 3: ok - multi-line values need quotes and are often mishandled
mijiw: variable 4: ok - secrets end up in .env files that get committed
mijiw: variable 5: ok - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
