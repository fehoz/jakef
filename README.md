# howac

howac checks cron schedules for slot map problems and prints a short, stable report you can diff in CI.

howac: compact cron utility for slot map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: day-of-month and day-of-week are OR-ed in classic cron, not AND-ed, and quiet hours spanning midnight need wrap-around logic.

## Usage

```sh
npx howac input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- @reboot and other macros are not portable across schedulers.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Time zones must be explicit or the host clock decides.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N expressions |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides.

## Example report

```
howac: expression 1: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
howac: expression 2: warn - quiet hours spanning midnight need wrap-around logic
howac: expression 3: warn - some implementations accept seconds as a sixth field and oth
howac: expression 4: warn - @reboot and other macros are not portable across schedulers
howac: expression 5: ok - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

howac only handles slot map for cron schedules. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
