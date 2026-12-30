# xojer

xojer grew out of a script I kept copying between projects to handle spring map in cron schedules.

xojer: compact cron utility for spring map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, some implementations accept seconds as a sixth field and others reject it. Second, daylight-saving transitions can skip or repeat a scheduled hour.

## Usage

```sh
npx xojer input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N expressions |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
xojer: expression 1: fix - some implementations accept seconds as a sixth field and oth
xojer: expression 2: fix - daylight-saving transitions can skip or repeat a scheduled h
xojer: expression 3: ok - time zones must be explicit or the host clock decides
xojer: expression 4: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
xojer: expression 5: ok - @reboot and other macros are not portable across schedulers
xojer: expression 6: fix - quiet hours spanning midnight need wrap-around logic
xojer: expression 7: ok - some implementations accept seconds as a sixth field and oth
xojer: expression 8: fix - daylight-saving transitions can skip or repeat a scheduled h
xojer: expression 9: ok - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
