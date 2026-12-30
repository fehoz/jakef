# pafer

pafer grew out of a script I kept copying between projects to handle export guard in environment files.

pafer: compact env utility for export guard (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, export prefixes are accepted by some loaders and not others. Second, secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx pafer input.env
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
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Duplicate keys silently override earlier ones.
- Multi-line values need quotes and are often mishandled.
- Variable expansion like ${VAR} is loader-specific.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific.

## Example report

```
pafer: variable 1: ok - export prefixes are accepted by some loaders and not others
pafer: variable 2: fix - secrets end up in .env files that get committed
pafer: variable 3: warn - .env files have no single standard for quoting or escaping
pafer: variable 4: ok - duplicate keys silently override earlier ones
pafer: variable 5: warn - multi-line values need quotes and are often mishandled
pafer: variable 6: ok - variable expansion like ${VAR} is loader-specific
pafer: variable 7: fix - export prefixes are accepted by some loaders and not others
pafer: variable 8: ok - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
