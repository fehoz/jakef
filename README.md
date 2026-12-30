# lezep

lezep is a small TypeScript tool for export scan on environment files: it reads input, reports what it finds, and exits with a clear status code.

lezep: compact env utility for export scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: secrets end up in .env files that get committed, and duplicate keys silently override earlier ones.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx lezep input.env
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
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping.

## Example report

```
lezep: variable 1: fix - secrets end up in .env files that get committed
lezep: variable 2: ok - duplicate keys silently override earlier ones
lezep: variable 3: warn - export prefixes are accepted by some loaders and not others
lezep: variable 4: fix - variable expansion like ${VAR} is loader-specific
lezep: variable 5: ok - multi-line values need quotes and are often mishandled
lezep: variable 6: warn - .env files have no single standard for quoting or escaping
lezep: variable 7: fix - secrets end up in .env files that get committed
lezep: variable 8: warn - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
