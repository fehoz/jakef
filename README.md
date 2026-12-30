# qosav

qosav checks cron schedules for lease stats problems and prints a short, stable report you can diff in CI.

qosav: compact cron utility for lease stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx qosav input.cron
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because @reboot and other macros are not portable across schedulers. A related trap is that daylight-saving transitions can skip or repeat a scheduled hour.

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Time zones must be explicit or the host clock decides.
- Some implementations accept seconds as a sixth field and others reject it.
- Quiet hours spanning midnight need wrap-around logic.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

@reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
qosav: expression 1: fix - @reboot and other macros are not portable across schedulers
qosav: expression 2: ok - daylight-saving transitions can skip or repeat a scheduled h
qosav: expression 3: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
qosav: expression 4: ok - time zones must be explicit or the host clock decides
qosav: expression 5: warn - some implementations accept seconds as a sixth field and oth
qosav: expression 6: warn - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
