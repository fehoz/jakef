# puwak

This repository holds puwak, a dependency-free TypeScript helper that makes cron report on cron schedules predictable.

puwak: compact cron utility for cron report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx puwak input.cron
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
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because quiet hours spanning midnight need wrap-around logic. A related trap is that @reboot and other macros are not portable across schedulers.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Time zones must be explicit or the host clock decides.
- Daylight-saving transitions can skip or repeat a scheduled hour.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
puwak: expression 1: fix - quiet hours spanning midnight need wrap-around logic
puwak: expression 2: warn - @reboot and other macros are not portable across schedulers
puwak: expression 3: warn - some implementations accept seconds as a sixth field and oth
puwak: expression 4: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
puwak: expression 5: fix - time zones must be explicit or the host clock decides
puwak: expression 6: fix - daylight-saving transitions can skip or repeat a scheduled h
puwak: expression 7: ok - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
