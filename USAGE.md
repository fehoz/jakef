# Using qeqon

This usage guide shows how to run qeqon on network identifiers, from a one-off ttl report check to a step in a CI job.

```sh
python -m qeqon input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N records |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
