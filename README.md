# kepah

kepah checks CSV files for sci score problems and prints a short, stable report you can diff in CI.

kepah: compact csv utility for sci score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because header names often differ only in case, spaces or punctuation. A related trap is that mixed line endings appear when files are concatenated.

## Usage

```sh
python -m kepah input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Excel adds a BOM and may use semicolons in some locales.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
kepah: row 1: warn - header names often differ only in case, spaces or punctuatio
kepah: row 2: ok - mixed line endings appear when files are concatenated
kepah: row 3: warn - empty trailing columns change the field count per row
kepah: row 4: ok - Excel adds a BOM and may use semicolons in some locales
kepah: row 5: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
kepah: row 6: ok - numeric-looking IDs lose leading zeros when opened in spread
kepah: row 7: warn - header names often differ only in case, spaces or punctuatio
kepah: row 8: warn - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

kepah only handles sci score for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
