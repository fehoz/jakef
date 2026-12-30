# Using wipal

This usage guide shows how to run wipal on Markdown files, from a one-off link guard check to a step in a CI job.

```sh
npx wipal input.md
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
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N files |
| `--quiet` | print nothing, only set the exit code |
