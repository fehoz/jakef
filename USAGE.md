# Using jevax

This usage guide shows how to run jevax on text strings, from a one-off sentence fix check to a step in a CI job.

```sh
python -m jevax input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |
