# luzaj

luzaj checks environment files for defaults stats problems and prints a short, stable report you can diff in CI.

luzaj: compact env utility for defaults stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: secrets end up in .env files that get committed, and multi-line values need quotes and are often mishandled.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx luzaj input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others.

## Example report

```
luzaj: variable 1: warn - secrets end up in .env files that get committed
luzaj: variable 2: ok - multi-line values need quotes and are often mishandled
luzaj: variable 3: fix - .env files have no single standard for quoting or escaping
luzaj: variable 4: fix - duplicate keys silently override earlier ones
luzaj: variable 5: warn - variable expansion like ${VAR} is loader-specific
luzaj: variable 6: ok - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
