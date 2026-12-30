# kelub

kelub grew out of a script I kept copying between projects to handle toml score in environment files.

kelub: compact env utility for toml score (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, duplicate keys silently override earlier ones. Second, .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx kelub input.env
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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Multi-line values need quotes and are often mishandled.
- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific.

## Example report

```
kelub: variable 1: warn - duplicate keys silently override earlier ones
kelub: variable 2: ok - .env files have no single standard for quoting or escaping
kelub: variable 3: warn - secrets end up in .env files that get committed
kelub: variable 4: ok - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

kelub only handles toml score for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
