# lifuv

This repository holds lifuv, a dependency-free TypeScript helper that makes skew summary on cron schedules predictable.

lifuv: compact cron utility for skew summary (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, time zones must be explicit or the host clock decides. Second, some implementations accept seconds as a sixth field and others reject it.

## Usage

```sh
npx lifuv input.cron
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
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Quiet hours spanning midnight need wrap-around logic.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N expressions |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
lifuv: expression 1: ok - time zones must be explicit or the host clock decides
lifuv: expression 2: warn - some implementations accept seconds as a sixth field and oth
lifuv: expression 3: warn - daylight-saving transitions can skip or repeat a scheduled h
lifuv: expression 4: fix - @reboot and other macros are not portable across schedulers
lifuv: expression 5: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
lifuv: expression 6: warn - quiet hours spanning midnight need wrap-around logic
lifuv: expression 7: ok - time zones must be explicit or the host clock decides
lifuv: expression 8: ok - some implementations accept seconds as a sixth field and oth
lifuv: expression 9: fix - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
