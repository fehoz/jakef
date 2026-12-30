# Using judet

This usage guide shows how to run judet on SQL statements, from a one-off explain guard check to a step in a CI job.

```sh
python -m judet input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
