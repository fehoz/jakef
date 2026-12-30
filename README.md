# bafin

bafin grew out of a script I kept copying between projects to handle pragma watch in SQL statements.

bafin: compact sql utility for pragma watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bafin input.sql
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
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Why

Two details cause most bugs here. First, keywords are case-insensitive but identifiers may not be. Second, NULL comparisons need IS NULL, not =.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- String literals may contain semicolons.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others.

## Example report

```
bafin: statement 1: warn - keywords are case-insensitive but identifiers may not be
bafin: statement 2: fix - NULL comparisons need IS NULL, not =
bafin: statement 3: ok - comments can hide parts of a statement from naive splitters
bafin: statement 4: warn - identifier quoting differs between dialects (double quotes, 
bafin: statement 5: ok - string literals may contain semicolons
bafin: statement 6: ok - a trailing semicolon is optional in some clients and require
bafin: statement 7: fix - keywords are case-insensitive but identifiers may not be
bafin: statement 8: fix - NULL comparisons need IS NULL, not =
bafin: statement 9: fix - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
