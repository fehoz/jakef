# kukic

kukic is a small Python tool for dup report on CSV files: it reads input, reports what it finds, and exits with a clear status code.

kukic: compact csv utility for dup report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: mixed line endings appear when files are concatenated, and header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kukic input.csv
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
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
kukic: row 1: fix - mixed line endings appear when files are concatenated
kukic: row 2: warn - header names often differ only in case, spaces or punctuatio
kukic: row 3: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
kukic: row 4: warn - Excel adds a BOM and may use semicolons in some locales
kukic: row 5: ok - empty trailing columns change the field count per row
kukic: row 6: warn - numeric-looking IDs lose leading zeros when opened in spread
kukic: row 7: warn - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
