# qanoq

qanoq checks SQL statements for explain stats problems and prints a short, stable report you can diff in CI.

qanoq: compact sql utility for explain stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qanoq input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, identifier quoting differs between dialects (double quotes, backticks, brackets). Second, a trailing semicolon is optional in some clients and required in others.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.
- String literals may contain semicolons.
- Comments can hide parts of a statement from naive splitters.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters.

## Example report

```
qanoq: statement 1: warn - identifier quoting differs between dialects (double quotes, 
qanoq: statement 2: warn - a trailing semicolon is optional in some clients and require
qanoq: statement 3: warn - keywords are case-insensitive but identifiers may not be
qanoq: statement 4: ok - NULL comparisons need IS NULL, not =
qanoq: statement 5: fix - string literals may contain semicolons
qanoq: statement 6: warn - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
