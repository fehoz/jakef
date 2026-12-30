# tahex

tahex is a small TypeScript tool for ini map on environment files: it reads input, reports what it finds, and exits with a clear status code.

tahex: compact env utility for ini map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx tahex input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because duplicate keys silently override earlier ones. A related trap is that export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.
- .env files have no single standard for quoting or escaping.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping.

## Example report

```
tahex: variable 1: warn - duplicate keys silently override earlier ones
tahex: variable 2: ok - export prefixes are accepted by some loaders and not others
tahex: variable 3: ok - variable expansion like ${VAR} is loader-specific
tahex: variable 4: warn - multi-line values need quotes and are often mishandled
tahex: variable 5: ok - secrets end up in .env files that get committed
tahex: variable 6: warn - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
