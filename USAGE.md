# Using laheh

This usage guide shows how to run laheh on Markdown files, from a one-off word audit check to a step in a CI job.

```sh
npx laheh input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |
