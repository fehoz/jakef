# xaluh

xaluh is a small TypeScript tool for jitter fix on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

xaluh: compact cron utility for jitter fix (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, daylight-saving transitions can skip or repeat a scheduled hour. Second, day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx xaluh input.cron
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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- @reboot and other macros are not portable across schedulers.
- Some implementations accept seconds as a sixth field and others reject it.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
xaluh: expression 1: warn - daylight-saving transitions can skip or repeat a scheduled h
xaluh: expression 2: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
xaluh: expression 3: warn - time zones must be explicit or the host clock decides
xaluh: expression 4: fix - @reboot and other macros are not portable across schedulers
xaluh: expression 5: ok - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
