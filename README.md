# doved

doved grew out of a script I kept copying between projects to handle dow count in cron schedules.

doved: compact cron utility for dow count (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx doved input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, time zones must be explicit or the host clock decides. Second, daylight-saving transitions can skip or repeat a scheduled hour.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- @reboot and other macros are not portable across schedulers.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
doved: expression 1: warn - time zones must be explicit or the host clock decides
doved: expression 2: warn - daylight-saving transitions can skip or repeat a scheduled h
doved: expression 3: ok - quiet hours spanning midnight need wrap-around logic
doved: expression 4: ok - @reboot and other macros are not portable across schedulers
doved: expression 5: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
doved: expression 6: ok - some implementations accept seconds as a sixth field and oth
doved: expression 7: warn - time zones must be explicit or the host clock decides
doved: expression 8: warn - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
