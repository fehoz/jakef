# gafen

gafen checks CSV files for row fix problems and prints a short, stable report you can diff in CI.

gafen: compact csv utility for row fix (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m gafen input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: numeric-looking IDs lose leading zeros when opened in spreadsheets, and empty trailing columns change the field count per row.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Header names often differ only in case, spaces or punctuation.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Mixed line endings appear when files are concatenated.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row. Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Mixed line endings appear when files are concatenated.

## Example report

```
gafen: row 1: ok - numeric-looking IDs lose leading zeros when opened in spread
gafen: row 2: ok - empty trailing columns change the field count per row
gafen: row 3: fix - Excel adds a BOM and may use semicolons in some locales
gafen: row 4: fix - header names often differ only in case, spaces or punctuatio
gafen: row 5: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
gafen: row 6: fix - mixed line endings appear when files are concatenated
gafen: row 7: warn - numeric-looking IDs lose leading zeros when opened in spread
gafen: row 8: warn - empty trailing columns change the field count per row
gafen: row 9: warn - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
