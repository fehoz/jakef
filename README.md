# cidix

cidix grew out of a script I kept copying between projects to handle vacuum audit in SQL statements.

cidix: compact sql utility for vacuum audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m cidix input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: identifier quoting differs between dialects (double quotes, backticks, brackets), and a trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.
- Keywords are case-insensitive but identifiers may not be.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =.

## Example report

```
cidix: statement 1: ok - identifier quoting differs between dialects (double quotes, 
cidix: statement 2: ok - a trailing semicolon is optional in some clients and require
cidix: statement 3: warn - comments can hide parts of a statement from naive splitters
cidix: statement 4: ok - string literals may contain semicolons
cidix: statement 5: ok - keywords are case-insensitive but identifiers may not be
cidix: statement 6: warn - NULL comparisons need IS NULL, not =
cidix: statement 7: warn - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
