# kekit

kekit grew out of a script I kept copying between projects to handle req score in environment files.

kekit: compact env utility for req score (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, duplicate keys silently override earlier ones. Second, export prefixes are accepted by some loaders and not others.

## Usage

```sh
npx kekit input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Multi-line values need quotes and are often mishandled.
- .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific.

## Example report

```
kekit: variable 1: warn - duplicate keys silently override earlier ones
kekit: variable 2: warn - export prefixes are accepted by some loaders and not others
kekit: variable 3: ok - secrets end up in .env files that get committed
kekit: variable 4: warn - multi-line values need quotes and are often mishandled
kekit: variable 5: fix - .env files have no single standard for quoting or escaping
kekit: variable 6: warn - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

kekit only handles req score for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest variable that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
