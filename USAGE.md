# Using kusij

This usage guide shows how to run kusij on HTTP exchanges, from a one-off rate diff check to a step in a CI job.

```sh
python -m kusij input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |
| `--quiet` | print nothing, only set the exit code |
