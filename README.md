# vuxuh

This repository holds vuxuh, a dependency-free TypeScript helper that makes secret trace on environment files predictable.

vuxuh: compact env utility for secret trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: duplicate keys silently override earlier ones, and .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx vuxuh input.env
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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed.

## Example report

```
vuxuh: variable 1: fix - duplicate keys silently override earlier ones
vuxuh: variable 2: fix - .env files have no single standard for quoting or escaping
vuxuh: variable 3: ok - export prefixes are accepted by some loaders and not others
vuxuh: variable 4: fix - variable expansion like ${VAR} is loader-specific
vuxuh: variable 5: ok - multi-line values need quotes and are often mishandled
vuxuh: variable 6: ok - secrets end up in .env files that get committed
vuxuh: variable 7: ok - duplicate keys silently override earlier ones
vuxuh: variable 8: ok - .env files have no single standard for quoting or escaping
vuxuh: variable 9: fix - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
