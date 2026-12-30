# sukav

sukav grew out of a script I kept copying between projects to handle bool lint in environment files.

sukav: compact env utility for bool lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx sukav input.env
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
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because export prefixes are accepted by some loaders and not others. A related trap is that multi-line values need quotes and are often mishandled.

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.
- Duplicate keys silently override earlier ones.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific.

## Example report

```
sukav: variable 1: ok - export prefixes are accepted by some loaders and not others
sukav: variable 2: fix - multi-line values need quotes and are often mishandled
sukav: variable 3: fix - .env files have no single standard for quoting or escaping
sukav: variable 4: ok - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

sukav only handles bool lint for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
