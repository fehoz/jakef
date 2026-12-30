# binoc

This repository holds binoc, a dependency-free TypeScript helper that makes var audit on environment files predictable.

binoc: compact env utility for var audit (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: export prefixes are accepted by some loaders and not others, and secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx binoc input.env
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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- .env files have no single standard for quoting or escaping.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled.

## Example report

```
binoc: variable 1: warn - export prefixes are accepted by some loaders and not others
binoc: variable 2: ok - secrets end up in .env files that get committed
binoc: variable 3: fix - duplicate keys silently override earlier ones
binoc: variable 4: fix - .env files have no single standard for quoting or escaping
binoc: variable 5: warn - variable expansion like ${VAR} is loader-specific
binoc: variable 6: ok - multi-line values need quotes and are often mishandled
binoc: variable 7: fix - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
