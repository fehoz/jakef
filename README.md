# bupod

bupod is a small Python tool for trigger scan on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

bupod: compact sql utility for trigger scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because NULL comparisons need IS NULL, not =. A related trap is that keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bupod input.sql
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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N statements |

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.
- A trailing semicolon is optional in some clients and required in others.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
bupod: statement 1: warn - NULL comparisons need IS NULL, not =
bupod: statement 2: fix - keywords are case-insensitive but identifiers may not be
bupod: statement 3: ok - comments can hide parts of a statement from naive splitters
bupod: statement 4: ok - string literals may contain semicolons
bupod: statement 5: ok - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
