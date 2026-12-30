# cikaw

cikaw is a small Python tool for row trace on CSV files: it reads input, reports what it finds, and exits with a clear status code.

cikaw: compact csv utility for row trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m cikaw input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because header names often differ only in case, spaces or punctuation. A related trap is that Excel adds a BOM and may use semicolons in some locales.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## FAQ

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Header names often differ only in case, spaces or punctuation. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
cikaw: row 1: warn - header names often differ only in case, spaces or punctuatio
cikaw: row 2: ok - Excel adds a BOM and may use semicolons in some locales
cikaw: row 3: fix - empty trailing columns change the field count per row
cikaw: row 4: warn - mixed line endings appear when files are concatenated
cikaw: row 5: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
cikaw: row 6: fix - numeric-looking IDs lose leading zeros when opened in spread
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
