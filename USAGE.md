# Using zigar

This usage guide shows how to run zigar on environment files, from a one-off bool report check to a step in a CI job.

```sh
npx zigar input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
