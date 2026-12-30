# nihuh

nihuh grew out of a script I kept copying between projects to handle secret lint in environment files.

nihuh: compact env utility for secret lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, multi-line values need quotes and are often mishandled. Second, secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx nihuh input.env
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
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- .env files have no single standard for quoting or escaping.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping.

## Example report

```
nihuh: variable 1: fix - multi-line values need quotes and are often mishandled
nihuh: variable 2: warn - secrets end up in .env files that get committed
nihuh: variable 3: fix - export prefixes are accepted by some loaders and not others
nihuh: variable 4: warn - duplicate keys silently override earlier ones
nihuh: variable 5: fix - variable expansion like ${VAR} is loader-specific
nihuh: variable 6: ok - .env files have no single standard for quoting or escaping
nihuh: variable 7: warn - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
