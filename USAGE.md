# Using xikuz

This usage guide shows how to run xikuz on checksums and digests, from a one-off nonce stats check to a step in a CI job.

```sh
npx xikuz input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
