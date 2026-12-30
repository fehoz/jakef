# Using beqid

This usage guide shows how to run beqid on Markdown files, from a one-off callout watch check to a step in a CI job.

```sh
npx beqid input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N files |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
