# qados

This repository holds qados, a dependency-free Python helper that makes trigger diff on SQL statements predictable.

qados: compact sql utility for trigger diff (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qados input.sql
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
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, identifier quoting differs between dialects (double quotes, backticks, brackets). Second, NULL comparisons need IS NULL, not =.

## Edge cases it handles

- String literals may contain semicolons.
- Comments can hide parts of a statement from naive splitters.
- Keywords are case-insensitive but identifiers may not be.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others.

## Example report

```
qados: statement 1: warn - identifier quoting differs between dialects (double quotes, 
qados: statement 2: fix - NULL comparisons need IS NULL, not =
qados: statement 3: ok - string literals may contain semicolons
qados: statement 4: fix - comments can hide parts of a statement from naive splitters
qados: statement 5: warn - keywords are case-insensitive but identifiers may not be
qados: statement 6: ok - a trailing semicolon is optional in some clients and require
qados: statement 7: ok - identifier quoting differs between dialects (double quotes, 
qados: statement 8: ok - NULL comparisons need IS NULL, not =
qados: statement 9: ok - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
