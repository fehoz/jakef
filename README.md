# pewuj

This repository holds pewuj, a dependency-free TypeScript helper that makes cron lint on cron schedules predictable.

pewuj: compact cron utility for cron lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because daylight-saving transitions can skip or repeat a scheduled hour. A related trap is that day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Usage

```sh
npx pewuj input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- Time zones must be explicit or the host clock decides.
- @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
pewuj: expression 1: fix - daylight-saving transitions can skip or repeat a scheduled h
pewuj: expression 2: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
pewuj: expression 3: fix - quiet hours spanning midnight need wrap-around logic
pewuj: expression 4: warn - time zones must be explicit or the host clock decides
pewuj: expression 5: warn - @reboot and other macros are not portable across schedulers
pewuj: expression 6: warn - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

pewuj only handles cron lint for cron schedules. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
