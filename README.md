# lowaf

lowaf grew out of a script I kept copying between projects to handle ini audit in environment files.

lowaf: compact env utility for ini audit (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx lowaf input.env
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, variable expansion like ${VAR} is loader-specific. Second, .env files have no single standard for quoting or escaping.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Duplicate keys silently override earlier ones.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed.

## Example report

```
lowaf: variable 1: fix - variable expansion like ${VAR} is loader-specific
lowaf: variable 2: ok - .env files have no single standard for quoting or escaping
lowaf: variable 3: fix - multi-line values need quotes and are often mishandled
lowaf: variable 4: fix - duplicate keys silently override earlier ones
lowaf: variable 5: ok - export prefixes are accepted by some loaders and not others
lowaf: variable 6: warn - secrets end up in .env files that get committed
lowaf: variable 7: ok - variable expansion like ${VAR} is loader-specific
lowaf: variable 8: fix - .env files have no single standard for quoting or escaping
lowaf: variable 9: fix - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
