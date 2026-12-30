# qaguk

qaguk checks environment files for path map problems and prints a short, stable report you can diff in CI.

qaguk: compact env utility for path map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx qaguk input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: multi-line values need quotes and are often mishandled, and secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping.

## Example report

```
qaguk: variable 1: warn - multi-line values need quotes and are often mishandled
qaguk: variable 2: warn - secrets end up in .env files that get committed
qaguk: variable 3: warn - export prefixes are accepted by some loaders and not others
qaguk: variable 4: ok - variable expansion like ${VAR} is loader-specific
qaguk: variable 5: fix - duplicate keys silently override earlier ones
qaguk: variable 6: warn - .env files have no single standard for quoting or escaping
qaguk: variable 7: fix - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
