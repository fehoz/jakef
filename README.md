# pakoz

pakoz checks CSV files for col stats problems and prints a short, stable report you can diff in CI.

pakoz: compact csv utility for col stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because numeric-looking IDs lose leading zeros when opened in spreadsheets. A related trap is that header names often differ only in case, spaces or punctuation.

## Usage

```sh
python -m pakoz input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Empty trailing columns change the field count per row.
- Excel adds a BOM and may use semicolons in some locales.
- Mixed line endings appear when files are concatenated.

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
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Empty trailing columns change the field count per row. Excel adds a BOM and may use semicolons in some locales. Mixed line endings appear when files are concatenated.

## Example report

```
pakoz: row 1: warn - numeric-looking IDs lose leading zeros when opened in spread
pakoz: row 2: fix - header names often differ only in case, spaces or punctuatio
pakoz: row 3: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
pakoz: row 4: ok - empty trailing columns change the field count per row
pakoz: row 5: warn - Excel adds a BOM and may use semicolons in some locales
pakoz: row 6: fix - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

pakoz only handles col stats for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
