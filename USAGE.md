# Using gafen

This usage guide shows how to run gafen on CSV files, from a one-off row fix check to a step in a CI job.

```sh
python -m gafen input.csv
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
| `--report json` | print findings as one JSON object per line |
