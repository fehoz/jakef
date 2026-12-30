# wuxah

wuxah checks cron schedules for cron trace problems and prints a short, stable report you can diff in CI.

wuxah: compact cron utility for cron trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Second, some implementations accept seconds as a sixth field and others reject it.

## Usage

```sh
npx wuxah input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- @reboot and other macros are not portable across schedulers.
- Quiet hours spanning midnight need wrap-around logic.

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
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides.

## Example report

```
wuxah: expression 1: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
wuxah: expression 2: ok - some implementations accept seconds as a sixth field and oth
wuxah: expression 3: warn - daylight-saving transitions can skip or repeat a scheduled h
wuxah: expression 4: fix - @reboot and other macros are not portable across schedulers
wuxah: expression 5: ok - quiet hours spanning midnight need wrap-around logic
wuxah: expression 6: ok - time zones must be explicit or the host clock decides
wuxah: expression 7: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
