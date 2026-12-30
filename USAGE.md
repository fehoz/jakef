# Using lifuv

This usage guide shows how to run lifuv on cron schedules, from a one-off skew summary check to a step in a CI job.

```sh
npx lifuv input.cron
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
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N expressions |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
