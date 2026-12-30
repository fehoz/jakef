# Using juvoh

This usage guide shows how to run juvoh on JSON documents, from a one-off big guard check to a step in a CI job.

```sh
npx juvoh input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N documents |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
