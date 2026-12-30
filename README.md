# mupaq

mupaq checks SQL statements for collate trace problems and prints a short, stable report you can diff in CI.

mupaq: compact sql utility for collate trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a trailing semicolon is optional in some clients and required in others, and identifier quoting differs between dialects (double quotes, backticks, brackets).

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m mupaq input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N statements |

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- Comments can hide parts of a statement from naive splitters.
- Keywords are case-insensitive but identifiers may not be.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons.

## Example report

```
mupaq: statement 1: warn - a trailing semicolon is optional in some clients and require
mupaq: statement 2: fix - identifier quoting differs between dialects (double quotes, 
mupaq: statement 3: ok - NULL comparisons need IS NULL, not =
mupaq: statement 4: ok - comments can hide parts of a statement from naive splitters
mupaq: statement 5: warn - keywords are case-insensitive but identifiers may not be
mupaq: statement 6: fix - string literals may contain semicolons
mupaq: statement 7: warn - a trailing semicolon is optional in some clients and require
mupaq: statement 8: fix - identifier quoting differs between dialects (double quotes, 
mupaq: statement 9: warn - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
