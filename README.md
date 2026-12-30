# muvop

muvop grew out of a script I kept copying between projects to handle skew audit in cron schedules.

muvop: compact cron utility for skew audit (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx muvop input.cron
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
| `--max N` | stop after N expressions |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Why

Two details cause most bugs here. First, some implementations accept seconds as a sixth field and others reject it. Second, @reboot and other macros are not portable across schedulers.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Quiet hours spanning midnight need wrap-around logic.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
muvop: expression 1: fix - some implementations accept seconds as a sixth field and oth
muvop: expression 2: warn - @reboot and other macros are not portable across schedulers
muvop: expression 3: ok - time zones must be explicit or the host clock decides
muvop: expression 4: fix - daylight-saving transitions can skip or repeat a scheduled h
muvop: expression 5: fix - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
