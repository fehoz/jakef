# cikek

This repository holds cikek, a dependency-free TypeScript helper that makes bool diff on environment files predictable.

cikek: compact env utility for bool diff (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: duplicate keys silently override earlier ones, and secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cikek input.env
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Multi-line values need quotes and are often mishandled.
- Variable expansion like ${VAR} is loader-specific.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others.

## Example report

```
cikek: variable 1: warn - duplicate keys silently override earlier ones
cikek: variable 2: warn - secrets end up in .env files that get committed
cikek: variable 3: fix - .env files have no single standard for quoting or escaping
cikek: variable 4: ok - multi-line values need quotes and are often mishandled
cikek: variable 5: ok - variable expansion like ${VAR} is loader-specific
cikek: variable 6: warn - export prefixes are accepted by some loaders and not others
cikek: variable 7: ok - duplicate keys silently override earlier ones
cikek: variable 8: fix - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
