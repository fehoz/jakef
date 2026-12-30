# dimef

dimef checks SQL statements for journal stats problems and prints a short, stable report you can diff in CI.

dimef: compact sql utility for journal stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m dimef input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a trailing semicolon is optional in some clients and required in others, and comments can hide parts of a statement from naive splitters.

## Edge cases it handles

- String literals may contain semicolons.
- NULL comparisons need IS NULL, not =.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. NULL comparisons need IS NULL, not =. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be.

## Example report

```
dimef: statement 1: fix - a trailing semicolon is optional in some clients and require
dimef: statement 2: fix - comments can hide parts of a statement from naive splitters
dimef: statement 3: fix - string literals may contain semicolons
dimef: statement 4: fix - NULL comparisons need IS NULL, not =
dimef: statement 5: fix - identifier quoting differs between dialects (double quotes, 
dimef: statement 6: fix - keywords are case-insensitive but identifiers may not be
dimef: statement 7: fix - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
