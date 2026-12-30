# cedes

cedes is a small TypeScript tool for sched lint on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

cedes: compact cron utility for sched lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cedes input.cron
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
| `--max N` | stop after N expressions |

## Why

The tool exists because quiet hours spanning midnight need wrap-around logic. A related trap is that day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Some implementations accept seconds as a sixth field and others reject it.
- Daylight-saving transitions can skip or repeat a scheduled hour.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Quiet hours spanning midnight need wrap-around logic. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers.

## Example report

```
cedes: expression 1: fix - quiet hours spanning midnight need wrap-around logic
cedes: expression 2: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
cedes: expression 3: fix - time zones must be explicit or the host clock decides
cedes: expression 4: warn - some implementations accept seconds as a sixth field and oth
cedes: expression 5: ok - daylight-saving transitions can skip or repeat a scheduled h
cedes: expression 6: ok - @reboot and other macros are not portable across schedulers
cedes: expression 7: warn - quiet hours spanning midnight need wrap-around logic
cedes: expression 8: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
