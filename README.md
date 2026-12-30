# lujab

This repository holds lujab, a dependency-free TypeScript helper that makes key trace on environment files predictable.

lujab: compact env utility for key trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because .env files have no single standard for quoting or escaping. A related trap is that export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx lujab input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

.env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific.

## Example report

```
lujab: variable 1: fix - .env files have no single standard for quoting or escaping
lujab: variable 2: warn - export prefixes are accepted by some loaders and not others
lujab: variable 3: ok - duplicate keys silently override earlier ones
lujab: variable 4: fix - multi-line values need quotes and are often mishandled
lujab: variable 5: fix - secrets end up in .env files that get committed
lujab: variable 6: fix - variable expansion like ${VAR} is loader-specific
lujab: variable 7: fix - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
