# ketin

ketin is a small TypeScript tool for quiet diff on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

ketin: compact cron utility for quiet diff (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx ketin input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, quiet hours spanning midnight need wrap-around logic. Second, some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- @reboot and other macros are not portable across schedulers.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N expressions |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers.

## Example report

```
ketin: expression 1: ok - quiet hours spanning midnight need wrap-around logic
ketin: expression 2: fix - some implementations accept seconds as a sixth field and oth
ketin: expression 3: ok - time zones must be explicit or the host clock decides
ketin: expression 4: fix - daylight-saving transitions can skip or repeat a scheduled h
ketin: expression 5: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
ketin: expression 6: fix - @reboot and other macros are not portable across schedulers
ketin: expression 7: fix - quiet hours spanning midnight need wrap-around logic
ketin: expression 8: ok - some implementations accept seconds as a sixth field and oth
ketin: expression 9: warn - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
