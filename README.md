# macut

This repository holds macut, a dependency-free Python helper that makes lock lint on SQL statements predictable.

macut: compact sql utility for lock lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: NULL comparisons need IS NULL, not =, and comments can hide parts of a statement from naive splitters.

## Usage

```sh
python -m macut input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- String literals may contain semicolons.
- A trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
macut: statement 1: warn - NULL comparisons need IS NULL, not =
macut: statement 2: warn - comments can hide parts of a statement from naive splitters
macut: statement 3: fix - keywords are case-insensitive but identifiers may not be
macut: statement 4: ok - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

macut only handles lock lint for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest statement that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
