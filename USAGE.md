# Using qobef

This usage guide shows how to run qobef on cron schedules, from a one-off missed scan check to a step in a CI job.

```sh
npx qobef input.cron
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
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N expressions |
| `--strict` | fail on the first problem instead of collecting all of them |
