# xojiv

xojiv grew out of a script I kept copying between projects to handle journal sort in SQL statements.

xojiv: compact sql utility for journal sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, comments can hide parts of a statement from naive splitters. Second, string literals may contain semicolons.

## Usage

```sh
python -m xojiv input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- NULL comparisons need IS NULL, not =.
- A trailing semicolon is optional in some clients and required in others.
- Keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be.

## Example report

```
xojiv: statement 1: fix - comments can hide parts of a statement from naive splitters
xojiv: statement 2: warn - string literals may contain semicolons
xojiv: statement 3: fix - identifier quoting differs between dialects (double quotes, 
xojiv: statement 4: warn - NULL comparisons need IS NULL, not =
xojiv: statement 5: warn - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

xojiv only handles journal sort for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
