# qagas

This repository holds qagas, a dependency-free TypeScript helper that makes cron stats on cron schedules predictable.

qagas: compact cron utility for cron stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, time zones must be explicit or the host clock decides. Second, quiet hours spanning midnight need wrap-around logic.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx qagas input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Time zones must be explicit or the host clock decides. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers.

## Example report

```
qagas: expression 1: fix - time zones must be explicit or the host clock decides
qagas: expression 2: fix - quiet hours spanning midnight need wrap-around logic
qagas: expression 3: ok - some implementations accept seconds as a sixth field and oth
qagas: expression 4: fix - daylight-saving transitions can skip or repeat a scheduled h
qagas: expression 5: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
qagas: expression 6: fix - @reboot and other macros are not portable across schedulers
qagas: expression 7: warn - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
