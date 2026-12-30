# Using tisec

This usage guide shows how to run tisec on JSON documents, from a one-off pointer score check to a step in a CI job.

```sh
npx tisec input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N documents |
| `--strict` | fail on the first problem instead of collecting all of them |
