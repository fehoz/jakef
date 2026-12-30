# qotev

qotev grew out of a script I kept copying between projects to handle unused lint in environment files.

qotev: compact env utility for unused lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, multi-line values need quotes and are often mishandled. Second, .env files have no single standard for quoting or escaping.

## Usage

```sh
npx qotev input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- Export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed.

## Example report

```
qotev: variable 1: warn - multi-line values need quotes and are often mishandled
qotev: variable 2: ok - .env files have no single standard for quoting or escaping
qotev: variable 3: ok - duplicate keys silently override earlier ones
qotev: variable 4: fix - variable expansion like ${VAR} is loader-specific
qotev: variable 5: fix - export prefixes are accepted by some loaders and not others
qotev: variable 6: ok - secrets end up in .env files that get committed
qotev: variable 7: ok - multi-line values need quotes and are often mishandled
qotev: variable 8: fix - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

qotev only handles unused lint for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
