# Using gejad

This usage guide shows how to run gejad on CSV files, from a one-off num fix check to a step in a CI job.

```sh
python -m gejad input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N rows |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
