# tovad

This repository holds tovad, a dependency-free TypeScript helper that makes dow stats on cron schedules predictable.

tovad: compact cron utility for dow stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, quiet hours spanning midnight need wrap-around logic. Second, time zones must be explicit or the host clock decides.

## Usage

```sh
npx tovad input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Some implementations accept seconds as a sixth field and others reject it.
- @reboot and other macros are not portable across schedulers.
- Daylight-saving transitions can skip or repeat a scheduled hour.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N expressions |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
tovad: expression 1: warn - quiet hours spanning midnight need wrap-around logic
tovad: expression 2: ok - time zones must be explicit or the host clock decides
tovad: expression 3: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
tovad: expression 4: fix - some implementations accept seconds as a sixth field and oth
tovad: expression 5: ok - @reboot and other macros are not portable across schedulers
tovad: expression 6: fix - daylight-saving transitions can skip or repeat a scheduled h
tovad: expression 7: fix - quiet hours spanning midnight need wrap-around logic
tovad: expression 8: warn - time zones must be explicit or the host clock decides
tovad: expression 9: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
