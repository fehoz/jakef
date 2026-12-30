# Using dunoc

This usage guide shows how to run dunoc on log files, from a one-off level sort check to a step in a CI job.

```sh
python -m dunoc input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |
| `--fix` | write a corrected copy next to the input |
