# feliv

feliv is a small Python tool for date count on CSV files: it reads input, reports what it finds, and exits with a clear status code.

feliv: compact csv utility for date count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because mixed line endings appear when files are concatenated. A related trap is that empty trailing columns change the field count per row.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m feliv input.csv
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
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Excel adds a BOM and may use semicolons in some locales.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
feliv: row 1: warn - mixed line endings appear when files are concatenated
feliv: row 2: warn - empty trailing columns change the field count per row
feliv: row 3: warn - header names often differ only in case, spaces or punctuatio
feliv: row 4: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
feliv: row 5: ok - Excel adds a BOM and may use semicolons in some locales
feliv: row 6: warn - numeric-looking IDs lose leading zeros when opened in spread
feliv: row 7: fix - mixed line endings appear when files are concatenated
feliv: row 8: fix - empty trailing columns change the field count per row
feliv: row 9: fix - header names often differ only in case, spaces or punctuatio
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
