# gepax

gepax checks SQL statements for fts audit problems and prints a short, stable report you can diff in CI.

gepax: compact sql utility for fts audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: NULL comparisons need IS NULL, not =, and keywords are case-insensitive but identifiers may not be.

## Usage

```sh
python -m gepax input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons.

## Example report

```
gepax: statement 1: fix - NULL comparisons need IS NULL, not =
gepax: statement 2: ok - keywords are case-insensitive but identifiers may not be
gepax: statement 3: fix - a trailing semicolon is optional in some clients and require
gepax: statement 4: fix - comments can hide parts of a statement from naive splitters
gepax: statement 5: warn - identifier quoting differs between dialects (double quotes, 
gepax: statement 6: ok - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

gepax only handles fts audit for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
