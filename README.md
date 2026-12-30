# xucik

xucik is a small TypeScript tool for step scan on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

xucik: compact cron utility for step scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: daylight-saving transitions can skip or repeat a scheduled hour, and some implementations accept seconds as a sixth field and others reject it.

## Usage

```sh
npx xucik input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
xucik: expression 1: fix - daylight-saving transitions can skip or repeat a scheduled h
xucik: expression 2: ok - some implementations accept seconds as a sixth field and oth
xucik: expression 3: warn - quiet hours spanning midnight need wrap-around logic
xucik: expression 4: fix - time zones must be explicit or the host clock decides
xucik: expression 5: fix - @reboot and other macros are not portable across schedulers
xucik: expression 6: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
xucik: expression 7: fix - daylight-saving transitions can skip or repeat a scheduled h
xucik: expression 8: fix - some implementations accept seconds as a sixth field and oth
xucik: expression 9: fix - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
