# regan

regan grew out of a script I kept copying between projects to handle page watch in SQL statements.

regan: compact sql utility for page watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: string literals may contain semicolons, and NULL comparisons need IS NULL, not =.

## Usage

```sh
python -m regan input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- A trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

String literals may contain semicolons. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be.

## Example report

```
regan: statement 1: ok - string literals may contain semicolons
regan: statement 2: fix - NULL comparisons need IS NULL, not =
regan: statement 3: ok - comments can hide parts of a statement from naive splitters
regan: statement 4: warn - identifier quoting differs between dialects (double quotes, 
regan: statement 5: fix - a trailing semicolon is optional in some clients and require
regan: statement 6: ok - keywords are case-insensitive but identifiers may not be
regan: statement 7: warn - string literals may contain semicolons
regan: statement 8: warn - NULL comparisons need IS NULL, not =
regan: statement 9: warn - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
