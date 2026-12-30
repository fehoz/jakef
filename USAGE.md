# Using qofek

This usage guide shows how to run qofek on Markdown files, from a one-off heading trace check to a step in a CI job.

```sh
npx qofek input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N files |
| `--quiet` | print nothing, only set the exit code |
