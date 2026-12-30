# wumih

This repository holds wumih, a dependency-free TypeScript helper that makes missed fix on cron schedules predictable.

wumih: compact cron utility for missed fix (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Second, @reboot and other macros are not portable across schedulers.

## Usage

```sh
npx wumih input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Time zones must be explicit or the host clock decides.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
wumih: expression 1: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
wumih: expression 2: warn - @reboot and other macros are not portable across schedulers
wumih: expression 3: ok - quiet hours spanning midnight need wrap-around logic
wumih: expression 4: fix - daylight-saving transitions can skip or repeat a scheduled h
wumih: expression 5: ok - time zones must be explicit or the host clock decides
wumih: expression 6: fix - some implementations accept seconds as a sixth field and oth
wumih: expression 7: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
wumih: expression 8: warn - @reboot and other macros are not portable across schedulers
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
