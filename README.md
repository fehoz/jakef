# fiqup

fiqup grew out of a script I kept copying between projects to handle var trace in environment files.

fiqup: compact env utility for var trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, .env files have no single standard for quoting or escaping. Second, duplicate keys silently override earlier ones.

## Usage

```sh
npx fiqup input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Variable expansion like ${VAR} is loader-specific.
- Export prefixes are accepted by some loaders and not others.
- Secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

.env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed.

## Example report

```
fiqup: variable 1: ok - .env files have no single standard for quoting or escaping
fiqup: variable 2: fix - duplicate keys silently override earlier ones
fiqup: variable 3: ok - multi-line values need quotes and are often mishandled
fiqup: variable 4: ok - variable expansion like ${VAR} is loader-specific
fiqup: variable 5: warn - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

fiqup only handles var trace for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest variable that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
