# betim

This repository holds betim, a dependency-free TypeScript helper that makes missed stats on cron schedules predictable.

betim: compact cron utility for missed stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx betim input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N expressions |

## Why

The tool exists because quiet hours spanning midnight need wrap-around logic. A related trap is that daylight-saving transitions can skip or repeat a scheduled hour.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- @reboot and other macros are not portable across schedulers.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour. Some implementations accept seconds as a sixth field and others reject it. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers. Time zones must be explicit or the host clock decides.

## Example report

```
betim: expression 1: fix - quiet hours spanning midnight need wrap-around logic
betim: expression 2: warn - daylight-saving transitions can skip or repeat a scheduled h
betim: expression 3: ok - some implementations accept seconds as a sixth field and oth
betim: expression 4: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
betim: expression 5: warn - @reboot and other macros are not portable across schedulers
betim: expression 6: ok - time zones must be explicit or the host clock decides
betim: expression 7: ok - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
