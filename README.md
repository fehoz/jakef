# reqax

reqax grew out of a script I kept copying between projects to handle bool trace in environment files.

reqax: compact env utility for bool trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx reqax input.env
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
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: secrets end up in .env files that get committed, and .env files have no single standard for quoting or escaping.

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled.

## Example report

```
reqax: variable 1: warn - secrets end up in .env files that get committed
reqax: variable 2: ok - .env files have no single standard for quoting or escaping
reqax: variable 3: fix - duplicate keys silently override earlier ones
reqax: variable 4: fix - variable expansion like ${VAR} is loader-specific
reqax: variable 5: fix - export prefixes are accepted by some loaders and not others
reqax: variable 6: warn - multi-line values need quotes and are often mishandled
reqax: variable 7: ok - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
