# lepun

lepun checks environment files for flag count problems and prints a short, stable report you can diff in CI.

lepun: compact env utility for flag count (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: export prefixes are accepted by some loaders and not others, and secrets end up in .env files that get committed.

## Usage

```sh
npx lepun input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Duplicate keys silently override earlier ones.
- Multi-line values need quotes and are often mishandled.
- Variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific.

## Example report

```
lepun: variable 1: ok - export prefixes are accepted by some loaders and not others
lepun: variable 2: fix - secrets end up in .env files that get committed
lepun: variable 3: warn - .env files have no single standard for quoting or escaping
lepun: variable 4: fix - duplicate keys silently override earlier ones
lepun: variable 5: warn - multi-line values need quotes and are often mishandled
lepun: variable 6: fix - variable expansion like ${VAR} is loader-specific
lepun: variable 7: warn - export prefixes are accepted by some loaders and not others
lepun: variable 8: warn - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

lepun only handles flag count for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
