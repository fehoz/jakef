# qiviz

This repository holds qiviz, a dependency-free Python helper that makes lock stats on SQL statements predictable.

qiviz: compact sql utility for lock stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: comments can hide parts of a statement from naive splitters, and keywords are case-insensitive but identifiers may not be.

## Usage

```sh
python -m qiviz input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- A trailing semicolon is optional in some clients and required in others.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- String literals may contain semicolons.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N statements |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons.

## Example report

```
qiviz: statement 1: warn - comments can hide parts of a statement from naive splitters
qiviz: statement 2: warn - keywords are case-insensitive but identifiers may not be
qiviz: statement 3: warn - NULL comparisons need IS NULL, not =
qiviz: statement 4: ok - a trailing semicolon is optional in some clients and require
qiviz: statement 5: warn - identifier quoting differs between dialects (double quotes, 
qiviz: statement 6: warn - string literals may contain semicolons
qiviz: statement 7: fix - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

qiviz only handles lock stats for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
