# zomel

zomel checks SQL statements for explain score problems and prints a short, stable report you can diff in CI.

zomel: compact sql utility for explain score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zomel input.sql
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
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because NULL comparisons need IS NULL, not =. A related trap is that a trailing semicolon is optional in some clients and required in others.

## Edge cases it handles

- String literals may contain semicolons.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Comments can hide parts of a statement from naive splitters.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be.

## Example report

```
zomel: statement 1: fix - NULL comparisons need IS NULL, not =
zomel: statement 2: ok - a trailing semicolon is optional in some clients and require
zomel: statement 3: fix - string literals may contain semicolons
zomel: statement 4: fix - identifier quoting differs between dialects (double quotes, 
zomel: statement 5: fix - comments can hide parts of a statement from naive splitters
zomel: statement 6: fix - keywords are case-insensitive but identifiers may not be
zomel: statement 7: warn - NULL comparisons need IS NULL, not =
zomel: statement 8: fix - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
