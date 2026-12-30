# Using niful

This usage guide shows how to run niful on CSV files, from a one-off num score check to a step in a CI job.

```sh
python -m niful input.csv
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
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |
