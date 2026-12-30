# qafal

This repository holds qafal, a dependency-free Python helper that makes page count on SQL statements predictable.

qafal: compact sql utility for page count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because comments can hide parts of a statement from naive splitters. A related trap is that a trailing semicolon is optional in some clients and required in others.

## Usage

```sh
python -m qafal input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Keywords are case-insensitive but identifiers may not be.
- String literals may contain semicolons.
- NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. NULL comparisons need IS NULL, not =.

## Example report

```
qafal: statement 1: warn - comments can hide parts of a statement from naive splitters
qafal: statement 2: ok - a trailing semicolon is optional in some clients and require
qafal: statement 3: ok - identifier quoting differs between dialects (double quotes, 
qafal: statement 4: ok - keywords are case-insensitive but identifiers may not be
qafal: statement 5: ok - string literals may contain semicolons
qafal: statement 6: fix - NULL comparisons need IS NULL, not =
qafal: statement 7: warn - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

qafal only handles page count for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
