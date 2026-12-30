# petiv

petiv grew out of a script I kept copying between projects to handle ragged count in CSV files.

petiv: compact csv utility for ragged count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because mixed line endings appear when files are concatenated. A related trap is that header names often differ only in case, spaces or punctuation.

## Usage

```sh
python -m petiv input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Excel adds a BOM and may use semicolons in some locales.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
petiv: row 1: fix - mixed line endings appear when files are concatenated
petiv: row 2: ok - header names often differ only in case, spaces or punctuatio
petiv: row 3: ok - empty trailing columns change the field count per row
petiv: row 4: ok - numeric-looking IDs lose leading zeros when opened in spread
petiv: row 5: ok - Excel adds a BOM and may use semicolons in some locales
petiv: row 6: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
petiv: row 7: warn - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
