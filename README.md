# foluq

foluq grew out of a script I kept copying between projects to handle view count in SQL statements.

foluq: compact sql utility for view count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, keywords are case-insensitive but identifiers may not be. Second, NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m foluq input.sql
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
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- String literals may contain semicolons.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- A trailing semicolon is optional in some clients and required in others.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters.

## Example report

```
foluq: statement 1: warn - keywords are case-insensitive but identifiers may not be
foluq: statement 2: ok - NULL comparisons need IS NULL, not =
foluq: statement 3: ok - string literals may contain semicolons
foluq: statement 4: ok - identifier quoting differs between dialects (double quotes, 
foluq: statement 5: ok - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
