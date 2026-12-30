# zotiq

zotiq checks environment files for ini sort problems and prints a short, stable report you can diff in CI.

zotiq: compact env utility for ini sort (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx zotiq input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: .env files have no single standard for quoting or escaping, and duplicate keys silently override earlier ones.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.
- Export prefixes are accepted by some loaders and not others.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

.env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled.

## Example report

```
zotiq: variable 1: ok - .env files have no single standard for quoting or escaping
zotiq: variable 2: fix - duplicate keys silently override earlier ones
zotiq: variable 3: warn - secrets end up in .env files that get committed
zotiq: variable 4: warn - variable expansion like ${VAR} is loader-specific
zotiq: variable 5: ok - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

zotiq only handles ini sort for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
