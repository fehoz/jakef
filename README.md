# zuner

zuner is a small TypeScript tool for bool scan on environment files: it reads input, reports what it finds, and exits with a clear status code.

zuner: compact env utility for bool scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because export prefixes are accepted by some loaders and not others. A related trap is that variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx zuner input.env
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
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Duplicate keys silently override earlier ones.
- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed.

## Example report

```
zuner: variable 1: warn - export prefixes are accepted by some loaders and not others
zuner: variable 2: ok - variable expansion like ${VAR} is loader-specific
zuner: variable 3: warn - .env files have no single standard for quoting or escaping
zuner: variable 4: fix - duplicate keys silently override earlier ones
zuner: variable 5: fix - multi-line values need quotes and are often mishandled
zuner: variable 6: ok - secrets end up in .env files that get committed
zuner: variable 7: fix - export prefixes are accepted by some loaders and not others
zuner: variable 8: warn - variable expansion like ${VAR} is loader-specific
zuner: variable 9: ok - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
