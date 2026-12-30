# zutit

zutit grew out of a script I kept copying between projects to handle wal stats in SQL statements.

zutit: compact sql utility for wal stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: NULL comparisons need IS NULL, not =, and keywords are case-insensitive but identifiers may not be.

## Usage

```sh
python -m zutit input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- A trailing semicolon is optional in some clients and required in others.
- String literals may contain semicolons.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons.

## Example report

```
zutit: statement 1: fix - NULL comparisons need IS NULL, not =
zutit: statement 2: ok - keywords are case-insensitive but identifiers may not be
zutit: statement 3: ok - comments can hide parts of a statement from naive splitters
zutit: statement 4: warn - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

zutit only handles wal stats for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest statement that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
