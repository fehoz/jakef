# vakar

vakar checks environment files for key scan problems and prints a short, stable report you can diff in CI.

vakar: compact env utility for key scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, .env files have no single standard for quoting or escaping. Second, export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx vakar input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

.env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed.

## Example report

```
vakar: variable 1: ok - .env files have no single standard for quoting or escaping
vakar: variable 2: fix - export prefixes are accepted by some loaders and not others
vakar: variable 3: warn - duplicate keys silently override earlier ones
vakar: variable 4: ok - variable expansion like ${VAR} is loader-specific
vakar: variable 5: ok - multi-line values need quotes and are often mishandled
vakar: variable 6: fix - secrets end up in .env files that get committed
vakar: variable 7: warn - .env files have no single standard for quoting or escaping
vakar: variable 8: fix - export prefixes are accepted by some loaders and not others
vakar: variable 9: ok - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
