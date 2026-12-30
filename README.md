# bacap

bacap checks cron schedules for next watch problems and prints a short, stable report you can diff in CI.

bacap: compact cron utility for next watch (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: time zones must be explicit or the host clock decides, and @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx bacap input.cron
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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Quiet hours spanning midnight need wrap-around logic.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
bacap: expression 1: ok - time zones must be explicit or the host clock decides
bacap: expression 2: ok - @reboot and other macros are not portable across schedulers
bacap: expression 3: warn - daylight-saving transitions can skip or repeat a scheduled h
bacap: expression 4: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
bacap: expression 5: fix - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
