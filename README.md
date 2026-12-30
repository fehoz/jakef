# pepur

pepur grew out of a script I kept copying between projects to handle next trace in cron schedules.

pepur: compact cron utility for next trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, @reboot and other macros are not portable across schedulers. Second, time zones must be explicit or the host clock decides.

## Usage

```sh
npx pepur input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Quiet hours spanning midnight need wrap-around logic.
- Some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

@reboot and other macros are not portable across schedulers. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
pepur: expression 1: ok - @reboot and other macros are not portable across schedulers
pepur: expression 2: fix - time zones must be explicit or the host clock decides
pepur: expression 3: fix - daylight-saving transitions can skip or repeat a scheduled h
pepur: expression 4: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
pepur: expression 5: fix - quiet hours spanning midnight need wrap-around logic
pepur: expression 6: fix - some implementations accept seconds as a sixth field and oth
pepur: expression 7: fix - @reboot and other macros are not portable across schedulers
pepur: expression 8: warn - time zones must be explicit or the host clock decides
pepur: expression 9: warn - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
