# qoniq

qoniq checks cron schedules for overlap stats problems and prints a short, stable report you can diff in CI.

qoniq: compact cron utility for overlap stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx qoniq input.cron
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
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Second, some implementations accept seconds as a sixth field and others reject it.

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- Time zones must be explicit or the host clock decides.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- @reboot and other macros are not portable across schedulers.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers.

## Example report

```
qoniq: expression 1: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
qoniq: expression 2: ok - some implementations accept seconds as a sixth field and oth
qoniq: expression 3: fix - quiet hours spanning midnight need wrap-around logic
qoniq: expression 4: ok - time zones must be explicit or the host clock decides
qoniq: expression 5: ok - daylight-saving transitions can skip or repeat a scheduled h
qoniq: expression 6: warn - @reboot and other macros are not portable across schedulers
qoniq: expression 7: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
qoniq: expression 8: ok - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
