# pupos

pupos checks SQL statements for trigger summary problems and prints a short, stable report you can diff in CI.

pupos: compact sql utility for trigger summary (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, identifier quoting differs between dialects (double quotes, backticks, brackets). Second, string literals may contain semicolons.

## Usage

```sh
python -m pupos input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others.

## Example report

```
pupos: statement 1: ok - identifier quoting differs between dialects (double quotes, 
pupos: statement 2: fix - string literals may contain semicolons
pupos: statement 3: fix - comments can hide parts of a statement from naive splitters
pupos: statement 4: warn - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

pupos only handles trigger summary for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest statement that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
