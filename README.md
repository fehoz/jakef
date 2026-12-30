# sehul

sehul is a small Python tool for seq sort on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

sehul: compact sql utility for seq sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: NULL comparisons need IS NULL, not =, and string literals may contain semicolons.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m sehul input.sql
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
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.
- Keywords are case-insensitive but identifiers may not be.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

NULL comparisons need IS NULL, not =. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
sehul: statement 1: ok - NULL comparisons need IS NULL, not =
sehul: statement 2: warn - string literals may contain semicolons
sehul: statement 3: warn - a trailing semicolon is optional in some clients and require
sehul: statement 4: ok - comments can hide parts of a statement from naive splitters
sehul: statement 5: warn - keywords are case-insensitive but identifiers may not be
sehul: statement 6: ok - identifier quoting differs between dialects (double quotes, 
sehul: statement 7: warn - NULL comparisons need IS NULL, not =
sehul: statement 8: warn - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
