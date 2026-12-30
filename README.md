# repuq

repuq grew out of a script I kept copying between projects to handle url watch in environment files.

repuq: compact env utility for url watch (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: duplicate keys silently override earlier ones, and secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx repuq input.env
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
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- .env files have no single standard for quoting or escaping.
- Multi-line values need quotes and are often mishandled.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others.

## Example report

```
repuq: variable 1: fix - duplicate keys silently override earlier ones
repuq: variable 2: fix - secrets end up in .env files that get committed
repuq: variable 3: ok - variable expansion like ${VAR} is loader-specific
repuq: variable 4: fix - .env files have no single standard for quoting or escaping
repuq: variable 5: fix - multi-line values need quotes and are often mishandled
repuq: variable 6: fix - export prefixes are accepted by some loaders and not others
repuq: variable 7: fix - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
