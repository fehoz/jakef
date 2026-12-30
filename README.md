# junon

junon is a small Python tool for delim count on CSV files: it reads input, reports what it finds, and exits with a clear status code.

junon: compact csv utility for delim count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m junon input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because mixed line endings appear when files are concatenated. A related trap is that header names often differ only in case, spaces or punctuation.

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.

## FAQ

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row.

## Example report

```
junon: row 1: warn - mixed line endings appear when files are concatenated
junon: row 2: fix - header names often differ only in case, spaces or punctuatio
junon: row 3: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
junon: row 4: ok - numeric-looking IDs lose leading zeros when opened in spread
junon: row 5: fix - Excel adds a BOM and may use semicolons in some locales
junon: row 6: warn - empty trailing columns change the field count per row
junon: row 7: warn - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
