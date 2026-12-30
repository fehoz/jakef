# pekoz

pekoz is a small TypeScript tool for missed score on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

pekoz: compact cron utility for missed score (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx pekoz input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: time zones must be explicit or the host clock decides, and @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- Quiet hours spanning midnight need wrap-around logic.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Some implementations accept seconds as a sixth field and others reject it.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
pekoz: expression 1: warn - time zones must be explicit or the host clock decides
pekoz: expression 2: warn - @reboot and other macros are not portable across schedulers
pekoz: expression 3: warn - daylight-saving transitions can skip or repeat a scheduled h
pekoz: expression 4: ok - quiet hours spanning midnight need wrap-around logic
pekoz: expression 5: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
