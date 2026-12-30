# dosaf

dosaf is a small Python tool for lock watch on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

dosaf: compact sql utility for lock watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: identifier quoting differs between dialects (double quotes, backticks, brackets), and NULL comparisons need IS NULL, not =.

## Usage

```sh
python -m dosaf input.sql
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
- A trailing semicolon is optional in some clients and required in others.
- String literals may contain semicolons.
- Keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be.

## Example report

```
dosaf: statement 1: ok - identifier quoting differs between dialects (double quotes, 
dosaf: statement 2: ok - NULL comparisons need IS NULL, not =
dosaf: statement 3: warn - comments can hide parts of a statement from naive splitters
dosaf: statement 4: warn - a trailing semicolon is optional in some clients and require
dosaf: statement 5: ok - string literals may contain semicolons
dosaf: statement 6: warn - keywords are case-insensitive but identifiers may not be
dosaf: statement 7: ok - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

dosaf only handles lock watch for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
