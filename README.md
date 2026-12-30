# vuhud

vuhud checks SQL statements for lock summary problems and prints a short, stable report you can diff in CI.

vuhud: compact sql utility for lock summary (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m vuhud input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because identifier quoting differs between dialects (double quotes, backticks, brackets). A related trap is that comments can hide parts of a statement from naive splitters.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- String literals may contain semicolons.
- A trailing semicolon is optional in some clients and required in others.
- Keywords are case-insensitive but identifiers may not be.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =.

## Example report

```
vuhud: statement 1: ok - identifier quoting differs between dialects (double quotes, 
vuhud: statement 2: fix - comments can hide parts of a statement from naive splitters
vuhud: statement 3: ok - string literals may contain semicolons
vuhud: statement 4: ok - a trailing semicolon is optional in some clients and require
vuhud: statement 5: warn - keywords are case-insensitive but identifiers may not be
vuhud: statement 6: warn - NULL comparisons need IS NULL, not =
vuhud: statement 7: fix - identifier quoting differs between dialects (double quotes, 
vuhud: statement 8: ok - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
