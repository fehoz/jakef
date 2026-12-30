# Using qaqub

This usage guide shows how to run qaqub on cron schedules, from a one-off step trace check to a step in a CI job.

```sh
npx qaqub input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N expressions |
| `--stdin` | read from standard input instead of a file |
