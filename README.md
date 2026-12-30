# hapek

hapek checks SQL statements for idx diff problems and prints a short, stable report you can diff in CI.

hapek: compact sql utility for idx diff (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because identifier quoting differs between dialects (double quotes, backticks, brackets). A related trap is that string literals may contain semicolons.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m hapek input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- Keywords are case-insensitive but identifiers may not be.
- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons. NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters.

## Example report

```
hapek: statement 1: fix - identifier quoting differs between dialects (double quotes, 
hapek: statement 2: warn - string literals may contain semicolons
hapek: statement 3: warn - NULL comparisons need IS NULL, not =
hapek: statement 4: ok - keywords are case-insensitive but identifiers may not be
hapek: statement 5: ok - a trailing semicolon is optional in some clients and require
hapek: statement 6: fix - comments can hide parts of a statement from naive splitters
hapek: statement 7: ok - identifier quoting differs between dialects (double quotes, 
hapek: statement 8: fix - string literals may contain semicolons
hapek: statement 9: fix - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
