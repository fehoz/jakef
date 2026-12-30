# zenuc

This repository holds zenuc, a dependency-free Python helper that makes col sort on CSV files predictable.

zenuc: compact csv utility for col sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zenuc input.csv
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
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because mixed line endings appear when files are concatenated. A related trap is that RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Edge cases it handles

- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Mixed line endings appear when files are concatenated. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation.

## Example report

```
zenuc: row 1: ok - mixed line endings appear when files are concatenated
zenuc: row 2: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
zenuc: row 3: warn - numeric-looking IDs lose leading zeros when opened in spread
zenuc: row 4: warn - Excel adds a BOM and may use semicolons in some locales
zenuc: row 5: warn - empty trailing columns change the field count per row
zenuc: row 6: fix - header names often differ only in case, spaces or punctuatio
zenuc: row 7: ok - mixed line endings appear when files are concatenated
zenuc: row 8: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
