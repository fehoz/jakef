# Using qewow

This usage guide shows how to run qewow on cron schedules, from a one-off step watch check to a step in a CI job.

```sh
npx qewow input.cron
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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
