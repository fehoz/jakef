# filas

filas is a small Python tool for eol audit on CSV files: it reads input, reports what it finds, and exits with a clear status code.

filas: compact csv utility for eol audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: mixed line endings appear when files are concatenated, and RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Usage

```sh
python -m filas input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Header names often differ only in case, spaces or punctuation.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N rows |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Mixed line endings appear when files are concatenated. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row.

## Example report

```
filas: row 1: fix - mixed line endings appear when files are concatenated
filas: row 2: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
filas: row 3: warn - Excel adds a BOM and may use semicolons in some locales
filas: row 4: warn - header names often differ only in case, spaces or punctuatio
filas: row 5: warn - numeric-looking IDs lose leading zeros when opened in spread
filas: row 6: warn - empty trailing columns change the field count per row
filas: row 7: fix - mixed line endings appear when files are concatenated
filas: row 8: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
filas: row 9: fix - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
