# juran

juran grew out of a script I kept copying between projects to handle quote scan in CSV files.

juran: compact csv utility for quote scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because mixed line endings appear when files are concatenated. A related trap is that empty trailing columns change the field count per row.

## Usage

```sh
python -m juran input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Excel adds a BOM and may use semicolons in some locales.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N rows |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
juran: row 1: warn - mixed line endings appear when files are concatenated
juran: row 2: warn - empty trailing columns change the field count per row
juran: row 3: fix - header names often differ only in case, spaces or punctuatio
juran: row 4: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
juran: row 5: fix - Excel adds a BOM and may use semicolons in some locales
juran: row 6: warn - numeric-looking IDs lose leading zeros when opened in spread
juran: row 7: ok - mixed line endings appear when files are concatenated
juran: row 8: warn - empty trailing columns change the field count per row
juran: row 9: ok - header names often differ only in case, spaces or punctuatio
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
