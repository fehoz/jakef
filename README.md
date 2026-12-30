# ralec

This repository holds ralec, a dependency-free TypeScript helper that makes window stats on cron schedules predictable.

ralec: compact cron utility for window stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because some implementations accept seconds as a sixth field and others reject it. A related trap is that quiet hours spanning midnight need wrap-around logic.

## Usage

```sh
npx ralec input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Time zones must be explicit or the host clock decides.
- @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N expressions |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers.

## Example report

```
ralec: expression 1: fix - some implementations accept seconds as a sixth field and oth
ralec: expression 2: ok - quiet hours spanning midnight need wrap-around logic
ralec: expression 3: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
ralec: expression 4: ok - daylight-saving transitions can skip or repeat a scheduled h
ralec: expression 5: warn - time zones must be explicit or the host clock decides
ralec: expression 6: warn - @reboot and other macros are not portable across schedulers
ralec: expression 7: fix - some implementations accept seconds as a sixth field and oth
ralec: expression 8: fix - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
