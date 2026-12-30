# Using cexin

This usage guide shows how to run cexin on SQL statements, from a one-off index stats check to a step in a CI job.

```sh
python -m cexin input.sql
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
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
