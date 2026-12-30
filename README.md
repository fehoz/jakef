# mamov

This repository holds mamov, a dependency-free TypeScript helper that makes spring scan on cron schedules predictable.

mamov: compact cron utility for spring scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, quiet hours spanning midnight need wrap-around logic. Second, some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx mamov input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N expressions |

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Time zones must be explicit or the host clock decides.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
mamov: expression 1: ok - quiet hours spanning midnight need wrap-around logic
mamov: expression 2: warn - some implementations accept seconds as a sixth field and oth
mamov: expression 3: ok - @reboot and other macros are not portable across schedulers
mamov: expression 4: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
mamov: expression 5: fix - time zones must be explicit or the host clock decides
mamov: expression 6: ok - daylight-saving transitions can skip or repeat a scheduled h
mamov: expression 7: warn - quiet hours spanning midnight need wrap-around logic
mamov: expression 8: fix - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
