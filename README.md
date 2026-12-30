# ruxow

ruxow checks cron schedules for next stats problems and prints a short, stable report you can diff in CI.

ruxow: compact cron utility for next stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx ruxow input.cron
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Why

Two details cause most bugs here. First, day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Second, daylight-saving transitions can skip or repeat a scheduled hour.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Some implementations accept seconds as a sixth field and others reject it.
- @reboot and other macros are not portable across schedulers.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
ruxow: expression 1: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
ruxow: expression 2: ok - daylight-saving transitions can skip or repeat a scheduled h
ruxow: expression 3: warn - time zones must be explicit or the host clock decides
ruxow: expression 4: fix - some implementations accept seconds as a sixth field and oth
ruxow: expression 5: fix - @reboot and other macros are not portable across schedulers
ruxow: expression 6: ok - quiet hours spanning midnight need wrap-around logic
ruxow: expression 7: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
ruxow: expression 8: ok - daylight-saving transitions can skip or repeat a scheduled h
ruxow: expression 9: warn - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
