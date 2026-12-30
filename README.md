# nemap

nemap grew out of a script I kept copying between projects to handle collate scan in SQL statements.

nemap: compact sql utility for collate scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m nemap input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, comments can hide parts of a statement from naive splitters. Second, keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- A trailing semicolon is optional in some clients and required in others.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons.

## Example report

```
nemap: statement 1: warn - comments can hide parts of a statement from naive splitters
nemap: statement 2: warn - keywords are case-insensitive but identifiers may not be
nemap: statement 3: ok - NULL comparisons need IS NULL, not =
nemap: statement 4: ok - identifier quoting differs between dialects (double quotes, 
nemap: statement 5: ok - a trailing semicolon is optional in some clients and require
nemap: statement 6: fix - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
