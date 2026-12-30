# tonav

tonav grew out of a script I kept copying between projects to handle unused watch in environment files.

tonav: compact env utility for unused watch (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because .env files have no single standard for quoting or escaping. A related trap is that multi-line values need quotes and are often mishandled.

## Usage

```sh
npx tonav input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.
- Secrets end up in .env files that get committed.
- Duplicate keys silently override earlier ones.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

.env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones.

## Example report

```
tonav: variable 1: fix - .env files have no single standard for quoting or escaping
tonav: variable 2: warn - multi-line values need quotes and are often mishandled
tonav: variable 3: fix - export prefixes are accepted by some loaders and not others
tonav: variable 4: warn - variable expansion like ${VAR} is loader-specific
tonav: variable 5: ok - secrets end up in .env files that get committed
tonav: variable 6: ok - duplicate keys silently override earlier ones
tonav: variable 7: warn - .env files have no single standard for quoting or escaping
tonav: variable 8: ok - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

tonav only handles unused watch for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
