# fidil

This repository holds fidil, a dependency-free Python helper that makes collate report on SQL statements predictable.

fidil: compact sql utility for collate report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m fidil input.sql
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
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: comments can hide parts of a statement from naive splitters, and keywords are case-insensitive but identifiers may not be.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- NULL comparisons need IS NULL, not =.
- A trailing semicolon is optional in some clients and required in others.
- String literals may contain semicolons.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons.

## Example report

```
fidil: statement 1: fix - comments can hide parts of a statement from naive splitters
fidil: statement 2: warn - keywords are case-insensitive but identifiers may not be
fidil: statement 3: fix - identifier quoting differs between dialects (double quotes, 
fidil: statement 4: warn - NULL comparisons need IS NULL, not =
fidil: statement 5: ok - a trailing semicolon is optional in some clients and require
fidil: statement 6: ok - string literals may contain semicolons
fidil: statement 7: fix - comments can hide parts of a statement from naive splitters
fidil: statement 8: fix - keywords are case-insensitive but identifiers may not be
fidil: statement 9: warn - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
