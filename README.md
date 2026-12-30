# hixeq

hixeq checks CSV files for delim score problems and prints a short, stable report you can diff in CI.

hixeq: compact csv utility for delim score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m hixeq input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because empty trailing columns change the field count per row. A related trap is that header names often differ only in case, spaces or punctuation.

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Excel adds a BOM and may use semicolons in some locales.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## FAQ

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
hixeq: row 1: warn - empty trailing columns change the field count per row
hixeq: row 2: warn - header names often differ only in case, spaces or punctuatio
hixeq: row 3: warn - mixed line endings appear when files are concatenated
hixeq: row 4: warn - numeric-looking IDs lose leading zeros when opened in spread
hixeq: row 5: ok - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

hixeq only handles delim score for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
