# qokad

qokad is a small Python tool for explain summary on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

qokad: compact sql utility for explain summary (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m qokad input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because identifier quoting differs between dialects (double quotes, backticks, brackets). A related trap is that keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- String literals may contain semicolons.
- Comments can hide parts of a statement from naive splitters.
- NULL comparisons need IS NULL, not =.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =.

## Example report

```
qokad: statement 1: warn - identifier quoting differs between dialects (double quotes, 
qokad: statement 2: ok - keywords are case-insensitive but identifiers may not be
qokad: statement 3: warn - a trailing semicolon is optional in some clients and require
qokad: statement 4: warn - string literals may contain semicolons
qokad: statement 5: warn - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
