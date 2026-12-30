# Using savut

This usage guide shows how to run savut on network identifiers, from a one-off subnet watch check to a step in a CI job.

```sh
python -m savut input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
