# liwex

liwex grew out of a script I kept copying between projects to handle collate stats in SQL statements.

liwex: compact sql utility for collate stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because identifier quoting differs between dialects (double quotes, backticks, brackets). A related trap is that comments can hide parts of a statement from naive splitters.

## Usage

```sh
python -m liwex input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- Keywords are case-insensitive but identifiers may not be.
- String literals may contain semicolons.
- A trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others.

## Example report

```
liwex: statement 1: ok - identifier quoting differs between dialects (double quotes, 
liwex: statement 2: fix - comments can hide parts of a statement from naive splitters
liwex: statement 3: warn - NULL comparisons need IS NULL, not =
liwex: statement 4: fix - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

liwex only handles collate stats for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
