# jedek

jedek grew out of a script I kept copying between projects to handle url map in environment files.

jedek: compact env utility for url map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, .env files have no single standard for quoting or escaping. Second, secrets end up in .env files that get committed.

## Usage

```sh
npx jedek input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

.env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones.

## Example report

```
jedek: variable 1: fix - .env files have no single standard for quoting or escaping
jedek: variable 2: fix - secrets end up in .env files that get committed
jedek: variable 3: fix - export prefixes are accepted by some loaders and not others
jedek: variable 4: fix - variable expansion like ${VAR} is loader-specific
jedek: variable 5: warn - multi-line values need quotes and are often mishandled
jedek: variable 6: fix - duplicate keys silently override earlier ones
jedek: variable 7: fix - .env files have no single standard for quoting or escaping
jedek: variable 8: ok - secrets end up in .env files that get committed
jedek: variable 9: warn - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

jedek only handles url map for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
