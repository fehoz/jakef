# mekax

This repository holds mekax, a dependency-free TypeScript helper that makes backoff diff on cron schedules predictable.

mekax: compact cron utility for backoff diff (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because @reboot and other macros are not portable across schedulers. A related trap is that daylight-saving transitions can skip or repeat a scheduled hour.

## Usage

```sh
npx mekax input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Quiet hours spanning midnight need wrap-around logic.
- Some implementations accept seconds as a sixth field and others reject it.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

@reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
mekax: expression 1: warn - @reboot and other macros are not portable across schedulers
mekax: expression 2: fix - daylight-saving transitions can skip or repeat a scheduled h
mekax: expression 3: fix - time zones must be explicit or the host clock decides
mekax: expression 4: warn - quiet hours spanning midnight need wrap-around logic
mekax: expression 5: warn - some implementations accept seconds as a sixth field and oth
mekax: expression 6: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
mekax: expression 7: ok - @reboot and other macros are not portable across schedulers
mekax: expression 8: warn - daylight-saving transitions can skip or repeat a scheduled h
mekax: expression 9: warn - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
