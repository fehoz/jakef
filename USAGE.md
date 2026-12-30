# Using nizer

This usage guide shows how to run nizer on cron schedules, from a one-off cadence diff check to a step in a CI job.

```sh
npx nizer input.cron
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
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
