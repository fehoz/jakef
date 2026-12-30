# funiz

funiz is a small TypeScript tool for skew lint on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

funiz: compact cron utility for skew lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx funiz input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: daylight-saving transitions can skip or repeat a scheduled hour, and some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- @reboot and other macros are not portable across schedulers.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Time zones must be explicit or the host clock decides.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides.

## Example report

```
funiz: expression 1: warn - daylight-saving transitions can skip or repeat a scheduled h
funiz: expression 2: fix - some implementations accept seconds as a sixth field and oth
funiz: expression 3: fix - quiet hours spanning midnight need wrap-around logic
funiz: expression 4: ok - @reboot and other macros are not portable across schedulers
funiz: expression 5: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
funiz: expression 6: fix - time zones must be explicit or the host clock decides
funiz: expression 7: ok - daylight-saving transitions can skip or repeat a scheduled h
funiz: expression 8: ok - some implementations accept seconds as a sixth field and oth
funiz: expression 9: fix - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
