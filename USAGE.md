# Using funiz

This usage guide shows how to run funiz on cron schedules, from a one-off skew lint check to a step in a CI job.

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

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
