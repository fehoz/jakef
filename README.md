# bahih

bahih checks SQL statements for journal count problems and prints a short, stable report you can diff in CI.

bahih: compact sql utility for journal count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bahih input.sql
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
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: string literals may contain semicolons, and comments can hide parts of a statement from naive splitters.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- NULL comparisons need IS NULL, not =.
- Keywords are case-insensitive but identifiers may not be.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others.

## Example report

```
bahih: statement 1: ok - string literals may contain semicolons
bahih: statement 2: fix - comments can hide parts of a statement from naive splitters
bahih: statement 3: warn - identifier quoting differs between dialects (double quotes, 
bahih: statement 4: ok - NULL comparisons need IS NULL, not =
bahih: statement 5: fix - keywords are case-insensitive but identifiers may not be
bahih: statement 6: fix - a trailing semicolon is optional in some clients and require
bahih: statement 7: warn - string literals may contain semicolons
bahih: statement 8: ok - comments can hide parts of a statement from naive splitters
bahih: statement 9: warn - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
