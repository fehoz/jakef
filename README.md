# vapeb

vapeb is a small TypeScript tool for key score on environment files: it reads input, reports what it finds, and exits with a clear status code.

vapeb: compact env utility for key score (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx vapeb input.env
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
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Why

Two details cause most bugs here. First, export prefixes are accepted by some loaders and not others. Second, duplicate keys silently override earlier ones.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Secrets end up in .env files that get committed.
- Multi-line values need quotes and are often mishandled.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping.

## Example report

```
vapeb: variable 1: warn - export prefixes are accepted by some loaders and not others
vapeb: variable 2: warn - duplicate keys silently override earlier ones
vapeb: variable 3: warn - variable expansion like ${VAR} is loader-specific
vapeb: variable 4: fix - secrets end up in .env files that get committed
vapeb: variable 5: fix - multi-line values need quotes and are often mishandled
vapeb: variable 6: fix - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

vapeb only handles key score for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
