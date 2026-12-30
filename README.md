# zigar

zigar is a small TypeScript tool for bool report on environment files: it reads input, reports what it finds, and exits with a clear status code.

zigar: compact env utility for bool report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx zigar input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: export prefixes are accepted by some loaders and not others, and secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Variable expansion like ${VAR} is loader-specific.
- .env files have no single standard for quoting or escaping.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones.

## Example report

```
zigar: variable 1: warn - export prefixes are accepted by some loaders and not others
zigar: variable 2: ok - secrets end up in .env files that get committed
zigar: variable 3: ok - multi-line values need quotes and are often mishandled
zigar: variable 4: ok - variable expansion like ${VAR} is loader-specific
zigar: variable 5: fix - .env files have no single standard for quoting or escaping
zigar: variable 6: ok - duplicate keys silently override earlier ones
zigar: variable 7: warn - export prefixes are accepted by some loaders and not others
zigar: variable 8: fix - secrets end up in .env files that get committed
zigar: variable 9: warn - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
