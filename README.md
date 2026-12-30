# wirod

This repository holds wirod, a dependency-free Python helper that makes pragma fix on SQL statements predictable.

wirod: compact sql utility for pragma fix (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m wirod input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a trailing semicolon is optional in some clients and required in others, and keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- NULL comparisons need IS NULL, not =.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. String literals may contain semicolons.

## Example report

```
wirod: statement 1: fix - a trailing semicolon is optional in some clients and require
wirod: statement 2: fix - keywords are case-insensitive but identifiers may not be
wirod: statement 3: ok - comments can hide parts of a statement from naive splitters
wirod: statement 4: fix - identifier quoting differs between dialects (double quotes, 
wirod: statement 5: fix - NULL comparisons need IS NULL, not =
wirod: statement 6: warn - string literals may contain semicolons
wirod: statement 7: fix - a trailing semicolon is optional in some clients and require
wirod: statement 8: warn - keywords are case-insensitive but identifiers may not be
wirod: statement 9: ok - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
