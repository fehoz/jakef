# bizez

bizez grew out of a script I kept copying between projects to handle collate diff in SQL statements.

bizez: compact sql utility for collate diff (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, NULL comparisons need IS NULL, not =. Second, string literals may contain semicolons.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bizez input.sql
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
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- A trailing semicolon is optional in some clients and required in others.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

NULL comparisons need IS NULL, not =. String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters.

## Example report

```
bizez: statement 1: fix - NULL comparisons need IS NULL, not =
bizez: statement 2: fix - string literals may contain semicolons
bizez: statement 3: ok - keywords are case-insensitive but identifiers may not be
bizez: statement 4: fix - a trailing semicolon is optional in some clients and require
bizez: statement 5: warn - identifier quoting differs between dialects (double quotes, 
bizez: statement 6: fix - comments can hide parts of a statement from naive splitters
bizez: statement 7: ok - NULL comparisons need IS NULL, not =
bizez: statement 8: fix - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

bizez only handles collate diff for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
