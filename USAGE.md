# Using sahab

This usage guide shows how to run sahab on log files, from a one-off trace report check to a step in a CI job.

```sh
python -m sahab input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
