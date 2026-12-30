# vufis

vufis grew out of a script I kept copying between projects to handle page score in SQL statements.

vufis: compact sql utility for page score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m vufis input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, a trailing semicolon is optional in some clients and required in others. Second, keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- String literals may contain semicolons.
- Comments can hide parts of a statement from naive splitters.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N statements |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
vufis: statement 1: warn - a trailing semicolon is optional in some clients and require
vufis: statement 2: warn - keywords are case-insensitive but identifiers may not be
vufis: statement 3: warn - NULL comparisons need IS NULL, not =
vufis: statement 4: fix - string literals may contain semicolons
vufis: statement 5: warn - comments can hide parts of a statement from naive splitters
vufis: statement 6: ok - identifier quoting differs between dialects (double quotes, 
vufis: statement 7: ok - a trailing semicolon is optional in some clients and require
vufis: statement 8: warn - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
