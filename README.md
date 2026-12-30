# porac

This repository holds porac, a dependency-free Python helper that makes explain trace on SQL statements predictable.

porac: compact sql utility for explain trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m porac input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N statements |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: string literals may contain semicolons, and keywords are case-insensitive but identifiers may not be.

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =.

## Example report

```
porac: statement 1: warn - string literals may contain semicolons
porac: statement 2: ok - keywords are case-insensitive but identifiers may not be
porac: statement 3: fix - a trailing semicolon is optional in some clients and require
porac: statement 4: fix - comments can hide parts of a statement from naive splitters
porac: statement 5: ok - identifier quoting differs between dialects (double quotes, 
porac: statement 6: ok - NULL comparisons need IS NULL, not =
porac: statement 7: warn - string literals may contain semicolons
porac: statement 8: ok - keywords are case-insensitive but identifiers may not be
porac: statement 9: fix - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
