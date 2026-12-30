# gesih

gesih is a small TypeScript tool for req count on environment files: it reads input, reports what it finds, and exits with a clear status code.

gesih: compact env utility for req count (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx gesih input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: duplicate keys silently override earlier ones, and .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled.

## Example report

```
gesih: variable 1: warn - duplicate keys silently override earlier ones
gesih: variable 2: fix - .env files have no single standard for quoting or escaping
gesih: variable 3: warn - variable expansion like ${VAR} is loader-specific
gesih: variable 4: warn - secrets end up in .env files that get committed
gesih: variable 5: ok - export prefixes are accepted by some loaders and not others
gesih: variable 6: fix - multi-line values need quotes and are often mishandled
gesih: variable 7: fix - duplicate keys silently override earlier ones
gesih: variable 8: fix - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
