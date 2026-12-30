# qagip

qagip checks environment files for port stats problems and prints a short, stable report you can diff in CI.

qagip: compact env utility for port stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: .env files have no single standard for quoting or escaping, and variable expansion like ${VAR} is loader-specific.

## Usage

```sh
npx qagip input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

.env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones.

## Example report

```
qagip: variable 1: ok - .env files have no single standard for quoting or escaping
qagip: variable 2: ok - variable expansion like ${VAR} is loader-specific
qagip: variable 3: warn - multi-line values need quotes and are often mishandled
qagip: variable 4: warn - secrets end up in .env files that get committed
qagip: variable 5: fix - export prefixes are accepted by some loaders and not others
qagip: variable 6: fix - duplicate keys silently override earlier ones
qagip: variable 7: warn - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

qagip only handles port stats for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
