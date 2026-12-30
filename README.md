# luvoq

luvoq checks cron schedules for window diff problems and prints a short, stable report you can diff in CI.

luvoq: compact cron utility for window diff (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx luvoq input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because quiet hours spanning midnight need wrap-around logic. A related trap is that @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Some implementations accept seconds as a sixth field and others reject it.
- Time zones must be explicit or the host clock decides.
- Daylight-saving transitions can skip or repeat a scheduled hour.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
luvoq: expression 1: warn - quiet hours spanning midnight need wrap-around logic
luvoq: expression 2: fix - @reboot and other macros are not portable across schedulers
luvoq: expression 3: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
luvoq: expression 4: ok - some implementations accept seconds as a sixth field and oth
luvoq: expression 5: ok - time zones must be explicit or the host clock decides
luvoq: expression 6: ok - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
