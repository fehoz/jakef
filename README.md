# mimeq

mimeq checks environment files for req audit problems and prints a short, stable report you can diff in CI.

mimeq: compact env utility for req audit (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: secrets end up in .env files that get committed, and multi-line values need quotes and are often mishandled.

## Usage

```sh
npx mimeq input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Export prefixes are accepted by some loaders and not others.
- .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones.

## Example report

```
mimeq: variable 1: fix - secrets end up in .env files that get committed
mimeq: variable 2: ok - multi-line values need quotes and are often mishandled
mimeq: variable 3: fix - variable expansion like ${VAR} is loader-specific
mimeq: variable 4: ok - export prefixes are accepted by some loaders and not others
mimeq: variable 5: fix - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

mimeq only handles req audit for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
