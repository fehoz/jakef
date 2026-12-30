# qusex

qusex checks cron schedules for missed diff problems and prints a short, stable report you can diff in CI.

qusex: compact cron utility for missed diff (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx qusex input.cron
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
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. A related trap is that daylight-saving transitions can skip or repeat a scheduled hour.

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- Some implementations accept seconds as a sixth field and others reject it.
- Time zones must be explicit or the host clock decides.

## FAQ

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers.

## Example report

```
qusex: expression 1: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
qusex: expression 2: ok - daylight-saving transitions can skip or repeat a scheduled h
qusex: expression 3: fix - quiet hours spanning midnight need wrap-around logic
qusex: expression 4: fix - some implementations accept seconds as a sixth field and oth
qusex: expression 5: warn - time zones must be explicit or the host clock decides
qusex: expression 6: warn - @reboot and other macros are not portable across schedulers
qusex: expression 7: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
qusex: expression 8: fix - daylight-saving transitions can skip or repeat a scheduled h
qusex: expression 9: ok - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
