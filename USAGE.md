# Using qafal

This usage guide shows how to run qafal on SQL statements, from a one-off page count check to a step in a CI job.

```sh
python -m qafal input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
