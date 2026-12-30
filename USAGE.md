# Using woqew

This usage guide shows how to run woqew on HTTP exchanges, from a one-off redirect lint check to a step in a CI job.

```sh
python -m woqew input.http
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
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N requests |
| `--strict` | fail on the first problem instead of collecting all of them |
