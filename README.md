# tinih

tinih is a small Python tool for null guard on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

tinih: compact sql utility for null guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tinih input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, a trailing semicolon is optional in some clients and required in others. Second, NULL comparisons need IS NULL, not =.

## Edge cases it handles

- String literals may contain semicolons.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Keywords are case-insensitive but identifiers may not be.
- Comments can hide parts of a statement from naive splitters.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters.

## Example report

```
tinih: statement 1: fix - a trailing semicolon is optional in some clients and require
tinih: statement 2: ok - NULL comparisons need IS NULL, not =
tinih: statement 3: ok - string literals may contain semicolons
tinih: statement 4: ok - identifier quoting differs between dialects (double quotes, 
tinih: statement 5: fix - keywords are case-insensitive but identifiers may not be
tinih: statement 6: ok - comments can hide parts of a statement from naive splitters
tinih: statement 7: ok - a trailing semicolon is optional in some clients and require
tinih: statement 8: warn - NULL comparisons need IS NULL, not =
tinih: statement 9: fix - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
