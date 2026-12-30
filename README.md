# hemiv

hemiv is a small TypeScript tool for sched fix on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

hemiv: compact cron utility for sched fix (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hemiv input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N expressions |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, daylight-saving transitions can skip or repeat a scheduled hour. Second, day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Quiet hours spanning midnight need wrap-around logic.
- @reboot and other macros are not portable across schedulers.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
hemiv: expression 1: warn - daylight-saving transitions can skip or repeat a scheduled h
hemiv: expression 2: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
hemiv: expression 3: warn - time zones must be explicit or the host clock decides
hemiv: expression 4: ok - quiet hours spanning midnight need wrap-around logic
hemiv: expression 5: ok - @reboot and other macros are not portable across schedulers
hemiv: expression 6: fix - some implementations accept seconds as a sixth field and oth
hemiv: expression 7: fix - daylight-saving transitions can skip or repeat a scheduled h
hemiv: expression 8: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
hemiv: expression 9: ok - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
