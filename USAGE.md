# Using woxet

This usage guide shows how to run woxet on SQL statements, from a one-off view diff check to a step in a CI job.

```sh
python -m woxet input.sql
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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |
