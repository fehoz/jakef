# Using seqet

This usage guide shows how to run seqet on text strings, from a one-off grapheme sort check to a step in a CI job.

```sh
python -m seqet input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
