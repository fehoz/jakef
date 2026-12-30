# qobib

qobib grew out of a script I kept copying between projects to handle seq lint in SQL statements.

qobib: compact sql utility for seq lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: keywords are case-insensitive but identifiers may not be, and a trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qobib input.sql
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- String literals may contain semicolons.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Comments can hide parts of a statement from naive splitters.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =.

## Example report

```
qobib: statement 1: ok - keywords are case-insensitive but identifiers may not be
qobib: statement 2: fix - a trailing semicolon is optional in some clients and require
qobib: statement 3: warn - string literals may contain semicolons
qobib: statement 4: fix - identifier quoting differs between dialects (double quotes, 
qobib: statement 5: warn - comments can hide parts of a statement from naive splitters
qobib: statement 6: warn - NULL comparisons need IS NULL, not =
qobib: statement 7: ok - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
