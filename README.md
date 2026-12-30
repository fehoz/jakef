# kajer

kajer is a small Python tool for index sort on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

kajer: compact sql utility for index sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kajer input.sql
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N statements |

## Why

The tool exists because a trailing semicolon is optional in some clients and required in others. A related trap is that NULL comparisons need IS NULL, not =.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- String literals may contain semicolons.
- Keywords are case-insensitive but identifiers may not be.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be.

## Example report

```
kajer: statement 1: warn - a trailing semicolon is optional in some clients and require
kajer: statement 2: ok - NULL comparisons need IS NULL, not =
kajer: statement 3: warn - comments can hide parts of a statement from naive splitters
kajer: statement 4: ok - identifier quoting differs between dialects (double quotes, 
kajer: statement 5: ok - string literals may contain semicolons
kajer: statement 6: warn - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
