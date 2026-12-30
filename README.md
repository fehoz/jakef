# huxit

huxit checks SQL statements for trigger guard problems and prints a short, stable report you can diff in CI.

huxit: compact sql utility for trigger guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because keywords are case-insensitive but identifiers may not be. A related trap is that identifier quoting differs between dialects (double quotes, backticks, brackets).

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m huxit input.sql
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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.
- NULL comparisons need IS NULL, not =.
- String literals may contain semicolons.

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =. String literals may contain semicolons.

## Example report

```
huxit: statement 1: fix - keywords are case-insensitive but identifiers may not be
huxit: statement 2: ok - identifier quoting differs between dialects (double quotes, 
huxit: statement 3: fix - a trailing semicolon is optional in some clients and require
huxit: statement 4: ok - comments can hide parts of a statement from naive splitters
huxit: statement 5: warn - NULL comparisons need IS NULL, not =
huxit: statement 6: warn - string literals may contain semicolons
huxit: statement 7: ok - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
