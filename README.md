# jebip

This repository holds jebip, a dependency-free Python helper that makes view fix on SQL statements predictable.

jebip: compact sql utility for view fix (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m jebip input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because a trailing semicolon is optional in some clients and required in others. A related trap is that NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- String literals may contain semicolons.
- Keywords are case-insensitive but identifiers may not be.
- Comments can hide parts of a statement from naive splitters.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N statements |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters.

## Example report

```
jebip: statement 1: warn - a trailing semicolon is optional in some clients and require
jebip: statement 2: warn - NULL comparisons need IS NULL, not =
jebip: statement 3: fix - identifier quoting differs between dialects (double quotes, 
jebip: statement 4: fix - string literals may contain semicolons
jebip: statement 5: warn - keywords are case-insensitive but identifiers may not be
jebip: statement 6: fix - comments can hide parts of a statement from naive splitters
jebip: statement 7: ok - a trailing semicolon is optional in some clients and require
jebip: statement 8: ok - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
