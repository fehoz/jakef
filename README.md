# higir

higir checks cron schedules for lease watch problems and prints a short, stable report you can diff in CI.

higir: compact cron utility for lease watch (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Second, daylight-saving transitions can skip or repeat a scheduled hour.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx higir input.cron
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
| `--max N` | stop after N expressions |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Quiet hours spanning midnight need wrap-around logic.
- @reboot and other macros are not portable across schedulers.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
higir: expression 1: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
higir: expression 2: ok - daylight-saving transitions can skip or repeat a scheduled h
higir: expression 3: ok - time zones must be explicit or the host clock decides
higir: expression 4: ok - quiet hours spanning midnight need wrap-around logic
higir: expression 5: ok - @reboot and other macros are not portable across schedulers
higir: expression 6: fix - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
