# cenad

This repository holds cenad, a dependency-free TypeScript helper that makes defaults map on environment files predictable.

cenad: compact env utility for defaults map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cenad input.env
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
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: multi-line values need quotes and are often mishandled, and .env files have no single standard for quoting or escaping.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others.

## Example report

```
cenad: variable 1: ok - multi-line values need quotes and are often mishandled
cenad: variable 2: warn - .env files have no single standard for quoting or escaping
cenad: variable 3: fix - secrets end up in .env files that get committed
cenad: variable 4: warn - duplicate keys silently override earlier ones
cenad: variable 5: warn - variable expansion like ${VAR} is loader-specific
cenad: variable 6: fix - export prefixes are accepted by some loaders and not others
cenad: variable 7: fix - multi-line values need quotes and are often mishandled
cenad: variable 8: ok - .env files have no single standard for quoting or escaping
cenad: variable 9: ok - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
