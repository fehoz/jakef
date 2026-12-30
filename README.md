# naquz

This repository holds naquz, a dependency-free Python helper that makes page report on SQL statements predictable.

naquz: compact sql utility for page report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m naquz input.sql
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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, identifier quoting differs between dialects (double quotes, backticks, brackets). Second, NULL comparisons need IS NULL, not =.

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- String literals may contain semicolons.
- Keywords are case-insensitive but identifiers may not be.
- Comments can hide parts of a statement from naive splitters.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters.

## Example report

```
naquz: statement 1: fix - identifier quoting differs between dialects (double quotes, 
naquz: statement 2: ok - NULL comparisons need IS NULL, not =
naquz: statement 3: ok - a trailing semicolon is optional in some clients and require
naquz: statement 4: warn - string literals may contain semicolons
naquz: statement 5: warn - keywords are case-insensitive but identifiers may not be
naquz: statement 6: ok - comments can hide parts of a statement from naive splitters
naquz: statement 7: fix - identifier quoting differs between dialects (double quotes, 
naquz: statement 8: warn - NULL comparisons need IS NULL, not =
naquz: statement 9: fix - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
