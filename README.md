# botuv

botuv grew out of a script I kept copying between projects to handle dow score in cron schedules.

botuv: compact cron utility for dow score (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, daylight-saving transitions can skip or repeat a scheduled hour. Second, some implementations accept seconds as a sixth field and others reject it.

## Usage

```sh
npx botuv input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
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
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
botuv: expression 1: warn - daylight-saving transitions can skip or repeat a scheduled h
botuv: expression 2: fix - some implementations accept seconds as a sixth field and oth
botuv: expression 3: ok - quiet hours spanning midnight need wrap-around logic
botuv: expression 4: warn - time zones must be explicit or the host clock decides
botuv: expression 5: warn - @reboot and other macros are not portable across schedulers
botuv: expression 6: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
botuv: expression 7: warn - daylight-saving transitions can skip or repeat a scheduled h
botuv: expression 8: warn - some implementations accept seconds as a sixth field and oth
botuv: expression 9: fix - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
