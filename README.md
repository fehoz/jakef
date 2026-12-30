# huqav

huqav checks cron schedules for skew scan problems and prints a short, stable report you can diff in CI.

huqav: compact cron utility for skew scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx huqav input.cron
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
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. A related trap is that daylight-saving transitions can skip or repeat a scheduled hour.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Some implementations accept seconds as a sixth field and others reject it.
- Quiet hours spanning midnight need wrap-around logic.
- @reboot and other macros are not portable across schedulers.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers.

## Example report

```
huqav: expression 1: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
huqav: expression 2: ok - daylight-saving transitions can skip or repeat a scheduled h
huqav: expression 3: warn - time zones must be explicit or the host clock decides
huqav: expression 4: warn - some implementations accept seconds as a sixth field and oth
huqav: expression 5: warn - quiet hours spanning midnight need wrap-around logic
huqav: expression 6: ok - @reboot and other macros are not portable across schedulers
huqav: expression 7: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
huqav: expression 8: warn - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
