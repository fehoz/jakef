# Using hemim

This usage guide shows how to run hemim on checksums and digests, from a one-off uuid sort check to a step in a CI job.

```sh
npx hemim input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |
