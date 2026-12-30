# Using zukus

This usage guide shows how to run zukus on SQL statements, from a one-off trigger stats check to a step in a CI job.

```sh
python -m zukus input.sql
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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |
