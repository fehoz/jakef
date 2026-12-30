# Using giqor

This usage guide shows how to run giqor on HTTP exchanges, from a one-off retry lint check to a step in a CI job.

```sh
python -m giqor input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
