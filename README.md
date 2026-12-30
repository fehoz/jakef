# fedof

fedof is a small Python tool for journal watch on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

fedof: compact sql utility for journal watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m fedof input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, string literals may contain semicolons. Second, identifier quoting differs between dialects (double quotes, backticks, brackets).

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.
- Comments can hide parts of a statement from naive splitters.
- A trailing semicolon is optional in some clients and required in others.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others.

## Example report

```
fedof: statement 1: ok - string literals may contain semicolons
fedof: statement 2: fix - identifier quoting differs between dialects (double quotes, 
fedof: statement 3: fix - keywords are case-insensitive but identifiers may not be
fedof: statement 4: warn - NULL comparisons need IS NULL, not =
fedof: statement 5: fix - comments can hide parts of a statement from naive splitters
fedof: statement 6: ok - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
