# dedaj

dedaj grew out of a script I kept copying between projects to handle spring score in cron schedules.

dedaj: compact cron utility for spring score (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: day-of-month and day-of-week are OR-ed in classic cron, not AND-ed, and @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx dedaj input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Some implementations accept seconds as a sixth field and others reject it.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides.

## Example report

```
dedaj: expression 1: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
dedaj: expression 2: fix - @reboot and other macros are not portable across schedulers
dedaj: expression 3: ok - quiet hours spanning midnight need wrap-around logic
dedaj: expression 4: fix - daylight-saving transitions can skip or repeat a scheduled h
dedaj: expression 5: fix - some implementations accept seconds as a sixth field and oth
dedaj: expression 6: ok - time zones must be explicit or the host clock decides
dedaj: expression 7: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
dedaj: expression 8: ok - @reboot and other macros are not portable across schedulers
dedaj: expression 9: warn - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
