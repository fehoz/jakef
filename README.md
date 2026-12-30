# sutas

sutas is a small TypeScript tool for missed trace on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

sutas: compact cron utility for missed trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: day-of-month and day-of-week are OR-ed in classic cron, not AND-ed, and some implementations accept seconds as a sixth field and others reject it.

## Usage

```sh
npx sutas input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Quiet hours spanning midnight need wrap-around logic.
- Time zones must be explicit or the host clock decides.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N expressions |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
sutas: expression 1: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
sutas: expression 2: ok - some implementations accept seconds as a sixth field and oth
sutas: expression 3: warn - @reboot and other macros are not portable across schedulers
sutas: expression 4: ok - quiet hours spanning midnight need wrap-around logic
sutas: expression 5: fix - time zones must be explicit or the host clock decides
sutas: expression 6: fix - daylight-saving transitions can skip or repeat a scheduled h
sutas: expression 7: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
sutas: expression 8: warn - some implementations accept seconds as a sixth field and oth
sutas: expression 9: warn - @reboot and other macros are not portable across schedulers
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
