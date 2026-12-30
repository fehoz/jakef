# nenic

nenic grew out of a script I kept copying between projects to handle dotenv report in environment files.

nenic: compact env utility for dotenv report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx nenic input.env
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, multi-line values need quotes and are often mishandled. Second, export prefixes are accepted by some loaders and not others.

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones.

## Example report

```
nenic: variable 1: warn - multi-line values need quotes and are often mishandled
nenic: variable 2: ok - export prefixes are accepted by some loaders and not others
nenic: variable 3: ok - .env files have no single standard for quoting or escaping
nenic: variable 4: warn - secrets end up in .env files that get committed
nenic: variable 5: warn - variable expansion like ${VAR} is loader-specific
nenic: variable 6: warn - duplicate keys silently override earlier ones
nenic: variable 7: ok - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
