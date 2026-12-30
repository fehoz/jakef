# zaqax

zaqax checks CSV files for quote fix problems and prints a short, stable report you can diff in CI.

zaqax: compact csv utility for quote fix (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, empty trailing columns change the field count per row. Second, RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Usage

```sh
python -m zaqax input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Mixed line endings appear when files are concatenated.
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
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Empty trailing columns change the field count per row. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
zaqax: row 1: ok - empty trailing columns change the field count per row
zaqax: row 2: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
zaqax: row 3: warn - Excel adds a BOM and may use semicolons in some locales
zaqax: row 4: warn - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

zaqax only handles quote fix for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
