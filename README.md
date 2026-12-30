# lited

lited grew out of a script I kept copying between projects to handle journal fix in SQL statements.

lited: compact sql utility for journal fix (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lited input.sql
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
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, a trailing semicolon is optional in some clients and required in others. Second, keywords are case-insensitive but identifiers may not be.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- String literals may contain semicolons.
- NULL comparisons need IS NULL, not =.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters.

## Example report

```
lited: statement 1: warn - a trailing semicolon is optional in some clients and require
lited: statement 2: fix - keywords are case-insensitive but identifiers may not be
lited: statement 3: warn - identifier quoting differs between dialects (double quotes, 
lited: statement 4: fix - string literals may contain semicolons
lited: statement 5: ok - NULL comparisons need IS NULL, not =
lited: statement 6: ok - comments can hide parts of a statement from naive splitters
lited: statement 7: fix - a trailing semicolon is optional in some clients and require
lited: statement 8: warn - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
