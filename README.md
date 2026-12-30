# vuwoz

vuwoz checks cron schedules for sched map problems and prints a short, stable report you can diff in CI.

vuwoz: compact cron utility for sched map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx vuwoz input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: @reboot and other macros are not portable across schedulers, and time zones must be explicit or the host clock decides.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Quiet hours spanning midnight need wrap-around logic.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

@reboot and other macros are not portable across schedulers. Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
vuwoz: expression 1: warn - @reboot and other macros are not portable across schedulers
vuwoz: expression 2: fix - time zones must be explicit or the host clock decides
vuwoz: expression 3: warn - some implementations accept seconds as a sixth field and oth
vuwoz: expression 4: warn - daylight-saving transitions can skip or repeat a scheduled h
vuwoz: expression 5: warn - quiet hours spanning midnight need wrap-around logic
vuwoz: expression 6: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
vuwoz: expression 7: warn - @reboot and other macros are not portable across schedulers
vuwoz: expression 8: fix - time zones must be explicit or the host clock decides
vuwoz: expression 9: ok - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
