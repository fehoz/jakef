# cexin

cexin checks SQL statements for index stats problems and prints a short, stable report you can diff in CI.

cexin: compact sql utility for index stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because comments can hide parts of a statement from naive splitters. A related trap is that identifier quoting differs between dialects (double quotes, backticks, brackets).

## Usage

```sh
python -m cexin input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- Keywords are case-insensitive but identifiers may not be.
- A trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons.

## Example report

```
cexin: statement 1: warn - comments can hide parts of a statement from naive splitters
cexin: statement 2: warn - identifier quoting differs between dialects (double quotes, 
cexin: statement 3: warn - NULL comparisons need IS NULL, not =
cexin: statement 4: warn - keywords are case-insensitive but identifiers may not be
cexin: statement 5: warn - a trailing semicolon is optional in some clients and require
cexin: statement 6: warn - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

cexin only handles index stats for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
