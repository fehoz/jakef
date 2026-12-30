# mamib

mamib is a small TypeScript tool for key watch on environment files: it reads input, reports what it finds, and exits with a clear status code.

mamib: compact env utility for key watch (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx mamib input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: multi-line values need quotes and are often mishandled, and duplicate keys silently override earlier ones.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others.

## Example report

```
mamib: variable 1: ok - multi-line values need quotes and are often mishandled
mamib: variable 2: fix - duplicate keys silently override earlier ones
mamib: variable 3: fix - variable expansion like ${VAR} is loader-specific
mamib: variable 4: ok - .env files have no single standard for quoting or escaping
mamib: variable 5: ok - secrets end up in .env files that get committed
mamib: variable 6: fix - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
