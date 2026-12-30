# relov

relov is a small Python tool for eol watch on CSV files: it reads input, reports what it finds, and exits with a clear status code.

relov: compact csv utility for eol watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m relov input.csv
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
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because RFC 4180 is followed loosely; quoted newlines inside fields are common. A related trap is that numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.
- Header names often differ only in case, spaces or punctuation.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation.

## Example report

```
relov: row 1: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
relov: row 2: warn - numeric-looking IDs lose leading zeros when opened in spread
relov: row 3: warn - mixed line endings appear when files are concatenated
relov: row 4: warn - Excel adds a BOM and may use semicolons in some locales
relov: row 5: warn - empty trailing columns change the field count per row
relov: row 6: fix - header names often differ only in case, spaces or punctuatio
relov: row 7: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
relov: row 8: fix - numeric-looking IDs lose leading zeros when opened in spread
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
