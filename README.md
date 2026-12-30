# jotap

This repository holds jotap, a dependency-free TypeScript helper that makes key map on environment files predictable.

jotap: compact env utility for key map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, multi-line values need quotes and are often mishandled. Second, duplicate keys silently override earlier ones.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx jotap input.env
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
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.
- Export prefixes are accepted by some loaders and not others.
- .env files have no single standard for quoting or escaping.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping.

## Example report

```
jotap: variable 1: warn - multi-line values need quotes and are often mishandled
jotap: variable 2: fix - duplicate keys silently override earlier ones
jotap: variable 3: ok - secrets end up in .env files that get committed
jotap: variable 4: warn - variable expansion like ${VAR} is loader-specific
jotap: variable 5: fix - export prefixes are accepted by some loaders and not others
jotap: variable 6: warn - .env files have no single standard for quoting or escaping
jotap: variable 7: ok - multi-line values need quotes and are often mishandled
jotap: variable 8: fix - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
