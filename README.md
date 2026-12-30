# kuvut

kuvut is a small TypeScript tool for bool map on environment files: it reads input, reports what it finds, and exits with a clear status code.

kuvut: compact env utility for bool map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx kuvut input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because .env files have no single standard for quoting or escaping. A related trap is that variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Multi-line values need quotes and are often mishandled.
- Export prefixes are accepted by some loaders and not others.
- Duplicate keys silently override earlier ones.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

.env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones.

## Example report

```
kuvut: variable 1: ok - .env files have no single standard for quoting or escaping
kuvut: variable 2: ok - variable expansion like ${VAR} is loader-specific
kuvut: variable 3: fix - secrets end up in .env files that get committed
kuvut: variable 4: warn - multi-line values need quotes and are often mishandled
kuvut: variable 5: warn - export prefixes are accepted by some loaders and not others
kuvut: variable 6: warn - duplicate keys silently override earlier ones
kuvut: variable 7: ok - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
